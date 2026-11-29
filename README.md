-- Script para Delta Executor
-- Painel estilo da foto + TP Instantâneo (3x menor)

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

if playerGui:FindFirstChild("TeleportUI") then
	playerGui.TeleportUI:Destroy()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TeleportUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

-- ===================== PAINEL PRINCIPAL (3x menor) =====================
local main = Instance.new("Frame")
main.Name = "Main"
main.Size = UDim2.new(0, 140, 0, 95)
main.Position = UDim2.new(0.5, -70, 0.5, -47)
main.BackgroundColor3 = Color3.fromRGB(175, 180, 190)
main.BorderSizePixel = 0
main.Active = true
main.Parent = screenGui

Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)

local mainStroke = Instance.new("UIStroke", main)
mainStroke.Color = Color3.fromRGB(100, 200, 255)
mainStroke.Thickness = 2
mainStroke.Transparency = 0.15

-- ===================== HEADER =====================
local header = Instance.new("Frame", main)
header.Size = UDim2.new(1, 0, 0, 22)
header.BackgroundTransparency = 1

local logo = Instance.new("TextLabel", header)
logo.Size = UDim2.new(0, 18, 0, 18)
logo.Position = UDim2.new(0.5, -9, 0, 2)
logo.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
logo.Text = "R"
logo.TextColor3 = Color3.fromRGB(30, 30, 30)
logo.TextSize = 12
logo.Font = Enum.Font.GothamBlack

Instance.new("UICorner", logo).CornerRadius = UDim.new(1, 0)
Instance.new("UIStroke", logo).Thickness = 1.5

local minimizeBtn = Instance.new("TextButton", header)
minimizeBtn.Size = UDim2.new(0, 16, 0, 16)
minimizeBtn.Position = UDim2.new(1, -20, 0, 3)
minimizeBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 45)
minimizeBtn.Text = "–"
minimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
minimizeBtn.TextSize = 14
minimizeBtn.Font = Enum.Font.GothamBold
minimizeBtn.AutoButtonColor = false

Instance.new("UICorner", minimizeBtn).CornerRadius = UDim.new(1, 0)

-- ===================== BOTÕES =====================
local function createBigButton(parent, yPos, emoji, text)
	local btn = Instance.new("TextButton", parent)
	btn.Size = UDim2.new(1, -16, 0, 30)
	btn.Position = UDim2.new(0, 8, 0, yPos)
	btn.BackgroundColor3 = Color3.fromRGB(160, 165, 175)
	btn.Text = ""
	btn.AutoButtonColor = false

	Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

	local stroke = Instance.new("UIStroke", btn)
	stroke.Color = Color3.fromRGB(100, 200, 255)
	stroke.Thickness = 1.5
	stroke.Transparency = 0.2

	local icon = Instance.new("TextLabel", btn)
	icon.Size = UDim2.new(0, 24, 0, 24)
	icon.Position = UDim2.new(0, 4, 0.5, -12)
	icon.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
	icon.BackgroundTransparency = 0.1
	icon.Text = emoji
	icon.TextSize = 16
	icon.Font = Enum.Font.GothamBold
	icon.TextColor3 = Color3.fromRGB(30, 30, 30)

	Instance.new("UICorner", icon).CornerRadius = UDim.new(0, 6)
	Instance.new("UIStroke", icon).Thickness = 1.2

	local label = Instance.new("TextLabel", btn)
	label.Size = UDim2.new(1, -36, 1, 0)
	label.Position = UDim2.new(0, 32, 0, 0)
	label.BackgroundTransparency = 1
	label.Text = text
	label.TextColor3 = Color3.fromRGB(255, 255, 255)
	label.TextSize = 16
	label.Font = Enum.Font.GothamBlack
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.TextStrokeTransparency = 0.4
	label.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)

	btn.MouseEnter:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.12), {BackgroundColor3 = Color3.fromRGB(175, 180, 190)}):Play()
	end)
	btn.MouseLeave:Connect(function()
		TweenService:Create(btn, TweenInfo.new(0.12), {BackgroundColor3 = Color3.fromRGB(160, 165, 175)}):Play()
	end)
	btn.MouseButton1Down:Connect(function()
		btn.BackgroundColor3 = Color3.fromRGB(140, 145, 155)
	end)
	btn.MouseButton1Up:Connect(function()
		btn.BackgroundColor3 = Color3.fromRGB(175, 180, 190)
	end)

	return btn
end

local casaBtn = createBigButton(main, 26, "🏠", "Casa")
local pcBtn   = createBigButton(main, 60, "💻", "PC")

-- ===================== ARRASTAR =====================
local dragging, dragStart, startPos

header.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = main.Position
	end
end)

header.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end)

UserInputService.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + delta.X, startPos.Y.Scale, startPos.Y.Offset + delta.Y)
	end
end)

-- ===================== MINIMIZAR =====================
local minimized = false
minimizeBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	if minimized then
		main.Size = UDim2.new(0, 140, 0, 24)
		casaBtn.Visible = false
		pcBtn.Visible = false
	else
		main.Size = UDim2.new(0, 140, 0, 95)
		casaBtn.Visible = true
		pcBtn.Visible = true
	end
end)

-- ===================== TP INSTANTÂNEO =====================
local positions = {
	Casa = Vector3.new(6.68, 3.00, 71.37),
	PC   = Vector3.new(0.33, 3.20, 9802.65)
}

local function teleportTo(pos)
	local char = player.Character
	if not char then return end
	local root = char:FindFirstChild("HumanoidRootPart")
	if not root then return end

	root.CFrame = CFrame.new(pos + Vector3.new(0, 3, 0))
	root.AssemblyLinearVelocity = Vector3.zero
	root.AssemblyAngularVelocity = Vector3.zero
end

casaBtn.MouseButton1Click:Connect(function()
	teleportTo(positions.Casa)
end)

pcBtn.MouseButton1Click:Connect(function()
	teleportTo(positions.PC)
end)

print("✅ Painel 3x menor carregado!")
