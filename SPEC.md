# Gobang Game Specification

## 1. Project Overview

- **Project Name**: gobang-game
- **Type**: Frontend Web Game
- **Core Functionality**: A classic Gomoku (Five in a Row) game where two players take turns placing stones on a 15x15 board, trying to get five stones in a row
- **Target Users**: Casual gamers looking for a quick two-player local game

## 2. UI/UX Specification

### Layout Structure

- **Header**: Game title and current player indicator
- **Main Content**: 15x15 Gobang board (centered)
- **Footer**: Game controls (Restart button, current turn indicator)

### Responsive Design

- Desktop: Board size 450px x 450px
- Mobile: Board size adapts to screen width (max 90vw)
- Minimum supported width: 320px

### Visual Design

#### Color Palette

- **Background**: `#1a1a2e` (deep navy)
- **Board Background**: `#deb887` (burlywood - wood texture feel)
- **Board Grid Lines**: `#5c4033` (dark brown)
- **Black Stone**: `#1a1a1a` with radial gradient to `#444444`
- **White Stone**: `#f5f5f5` with radial gradient to `#ffffff`
- **Accent/Highlight**: `#e94560` (vibrant red for winning line)
- **Text Primary**: `#eaeaea`
- **Text Secondary**: `#a0a0a0`
- **Button Primary**: `#e94560`
- **Button Hover**: `#ff6b6b`

#### Typography

- **Font Family**: "Noto Sans SC", "Segoe UI", sans-serif
- **Title**: 28px, bold, letter-spacing: 2px
- **Status Text**: 18px, medium weight
- **Button Text**: 16px, bold

#### Spacing

- Board padding: 15px
- Cell size: 30px (15x15 grid)
- Stone size: 26px (with shadow effect)
- Control button margin: 20px

### Components

#### Game Board
- 15x15 grid with intersection points
- Subtle wood texture background
- Grid lines drawn on intersections
- Hover effect showing valid placement position

#### Stone Pieces
- Circular with 3D gradient effect
- Box shadow for depth
- Subtle transition animation on placement (scale 0 to 1)

#### Status Display
- Current player indicator with colored dot
- Win announcement overlay

#### Restart Button
- Rounded corners (8px)
- Hover state with color change
- Active state with slight scale down

## 3. Functionality Specification

### Core Features

1. **Two-Player Local Mode**
   - Black plays first
   - Players alternate turns
   - No AI (human vs human)

2. **Game Board**
   - 15x15 intersections
   - Click to place stone
   - Invalid moves prevented (occupied positions)

3. **Win Detection**
   - Check horizontally, vertically, and diagonally
   - Highlight winning five stones
   - Display winner announcement

4. **Game Controls**
   - Restart button to reset game
   - Clear all stones and restart with black

### User Interactions

- Click on empty intersection → place stone
- Click on restart button → reset game
- Hover on board → show ghost stone at position

### Edge Cases

- Clicking on occupied position: ignored
- Clicking outside board: ignored
- Win state: no more moves allowed until restart

## 4. Acceptance Criteria

- [ ] Board renders as 15x15 grid with proper styling
- [ ] Players can alternate placing black and white stones
- [ ] Cannot place stone on occupied position
- [ ] Game correctly detects horizontal five-in-a-row
- [ ] Game correctly detects vertical five-in-a-row
- [ ] Game correctly detects diagonal five-in-a-row
- [ ] Winning line is visually highlighted
- [ ] Winner announcement displays correctly
- [ ] Restart button resets entire game state
- [ ] Hover effect shows ghost stone
- [ ] Stone placement has smooth animation
- [ ] Responsive design works on mobile and desktop
