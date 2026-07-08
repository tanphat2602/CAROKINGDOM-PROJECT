# CARO KINGDOMS - Bao Cao Du An Hoan Chinh

## Mục lục
1. [Giới thiệu đồ án](#1-giới-thiệu-đồ-án)
2. [Công nghệ sử dụng](#2-công-nghệ-sử-dụng)
3. [Cấu trúc dự án](#3-cấu-trúc-dự-án)
4. [Các chức năng chính](#4-các-chức-năng-chính)
5. [Hệ thống Heroes và Kỹ năng](#5-hệ-thống-heroes-và-kỹ-năng)
6. [Các chế độ chơi](#6-các-chế-độ-chơi)
7. [Hệ thống xếp hạng ELO](#7-hệ-thống-xếp-hạng-elo)
8. [API Endpoints](#8-api-endpoints)
9. [Database Schema](#9-database-schema)
10. [Cách chạy dự án](#10-cách-chạy-dự-án)
11. [Hướng dẫn sử dụng](#11-hướng-dẫn-sử-dụng)

---

## 1. Giới thiệu đồ án

### 1.1 Tổng quan
**Caro Kingdoms** là một ứng dụng web chơi game Caro (Cờ Carô) trực tuyến được phát triển với hệ thống anh hùng (Heroes) độc đáo, nhiều chế độ chơi đa dạng và tính năng xã hội.

### 1.2 Đặc điểm nổi bật
- **3 Chế độ chơi:** Classic, Chiếm Vùng (Control), Cuộc Chiến HP
- **Hệ thống Hero:** 12 anh hùng với kỹ năng đặc biệt riêng biệt
- **Real-time Gaming:** Chơi PVP trực tiếp qua WebSocket
- **AI Opponent:** 3 cấp độ khó (Easy, Medium, Hard)
- **Hệ thống xếp hạng:** ELO Rating với nhiều bậc rank
- **Cửa hàng:** Mua coin và hero cao cấp
- **Giao diện Medieval:** Theme phong cách lâu đài, quân sự

---

## 2. Công nghệ sử dụng

### 2.1 Frontend

| Thư viện | Phiên bản | Mô tả |
|----------|-----------|-------|
| **React** | 19.2.0 | Thư viện UI chính |
| **React DOM** | 19.2.0 | DOM rendering cho React |
| **React Router** | 7.11.0 | Điều hướng SPA |
| **Axios** | 1.13.2 | HTTP client cho API calls |
| **STOMP.js** | 7.2.1 | WebSocket STOMP protocol |
| **SockJS Client** | 1.6.1 | WebSocket polyfill |
| **MSW** | 2.12.14 | Mock Service Worker cho dev |

### 2.2 Frontend Dev Tools

| Tool | Mô tả |
|------|-------|
| **Vite** | Bundler và dev server (rolldown-vite 7.2.5) |
| **ESLint** | Code linting |
| **React Refresh** | Hot module replacement |

### 2.3 Backend

| Thư viện | Phiên bản | Mô tả |
|----------|-----------|-------|
| **Spring Boot** | 4.0.1 | Framework backend chính |
| **Spring Data JPA** | - | ORM và data access |
| **Spring Security** | - | Authentication & Authorization |
| **Spring Validation** | - | Input validation |
| **Spring WebSocket** | - | Real-time communication |

### 2.4 Backend Libraries

| Thư viện | Phiên bản | Mô tả |
|----------|-----------|-------|
| **SQLite JDBC** | 3.46.1.0 | Database driver |
| **JWT (jjwt)** | 0.12.3 | JSON Web Token authentication |
| **Lombok** | - | Boilerplate code reduction |
| **Hibernate SQLite Dialect** | - | SQLite support cho Hibernate |

### 2.5 Build Tools

| Tool | Mô tả |
|------|-------|
| **Maven** | Backend build tool |
| **npm** | Frontend package manager |
| **Java 17** | Backend runtime |

---

## 3. Cấu trúc dự án

```
caro/
├── backend/                          # Spring Boot Backend
│   ├── src/main/java/com/example/backend/
│   │   ├── BackendApplication.java   # Main application class
│   │   ├── controller/               # REST Controllers
│   │   │   ├── AuthController.java   # Authentication APIs
│   │   │   ├── GameController.java   # Game management APIs
│   │   │   ├── UserController.java   # User profile APIs
│   │   │   ├── HeroController.java   # Hero management APIs
│   │   │   ├── ShopController.java   # Shop & payment APIs
│   │   │   └── AdminController.java  # Admin APIs
│   │   ├── service/                  # Business Logic Layer
│   │   │   ├── AuthService.java
│   │   │   ├── GameService.java
│   │   │   ├── UserService.java
│   │   │   ├── HeroService.java
│   │   │   ├── GameLogicService.java # Game rules & AI
│   │   │   └── ShopService.java
│   │   ├── repository/               # Data Access Layer
│   │   │   ├── UserRepository.java
│   │   │   ├── GameRepository.java
│   │   │   ├── HeroRepository.java
│   │   │   └── ...
│   │   ├── entity/                   # JPA Entities
│   │   │   ├── User.java
│   │   │   ├── Game.java
│   │   │   ├── Hero.java
│   │   │   ├── Skill.java
│   │   │   └── ...
│   │   ├── dto/                      # Data Transfer Objects
│   │   ├── config/                   # Configuration Classes
│   │   │   ├── SecurityConfig.java   # Spring Security config
│   │   │   ├── WebSocketConfig.java  # WebSocket setup
│   │   │   └── CorsConfig.java       # CORS settings
│   │   ├── security/                 # Security Components
│   │   │   ├── JwtTokenProvider.java # JWT generation/validation
│   │   │   └── JwtAuthFilter.java    # JWT filter
│   │   ├── websocket/                # WebSocket Handlers
│   │   │   └── GameWebSocketHandler.java
│   │   └── exception/                 # Exception Handling
│   │       ├── GlobalExceptionHandler.java
│   │       └── CustomExceptions.java
│   └── src/main/resources/
│       ├── application.yaml          # App configuration
│       └── data.sql                  # Initial data (heroes)
│
└── frontend/                         # React Frontend
    ├── public/                        # Static assets
    │   ├── favicon.ico
    │   └── msw/                       # MSW service worker
    ├── src/
    │   ├── main.jsx                  # React entry point
    │   ├── App.jsx                   # Main app component
    │   ├── App.css                   # Global styles
    │   ├── api/                      # API configuration
    │   │   ├── axiosClient.js        # Axios instance
    │   │   └── endpoints.js          # API endpoints
    │   ├── services/                 # Service modules
    │   │   ├── api.js                # REST API calls
    │   │   └── websocket.js          # WebSocket service
    │   ├── context/                  # React Context
    │   │   └── AuthContext.jsx       # Auth state management
    │   ├── hooks/                    # Custom React Hooks
    │   │   ├── useAuth.js
    │   │   └── useWebSocket.js
    │   ├── pages/                    # Page Components
    │   │   ├── LandingPage.jsx       # Landing/Home page
    │   │   ├── Home.jsx              # Game lobby
    │   │   ├── GameBoard.jsx         # Main game board
    │   │   ├── ProfilePage.jsx       # User profile
    │   │   ├── Shop.jsx              # In-game shop
    │   │   └── AdminDashboard.jsx    # Admin panel
    │   ├── components/               # Reusable Components
    │   │   ├── Auth.jsx              # Login/Register forms
    │   │   ├── HeroSelection.jsx     # Hero picker
    │   │   ├── SkillPanel.jsx        # Skill UI
    │   │   ├── GameBoard.css         # Board styles
    │   │   ├── Navbar.jsx            # Navigation
    │   │   └── ...
    │   └── mocks/                    # MSW Mock Handlers
    │       ├── browser.js
    │       └── handlers.js
    ├── index.html
    ├── package.json
    └── vite.config.js
```

---

## 4. Các chức năng chính

### 4.1 Xác thực người dùng (Authentication)

**Tính năng:**
- Đăng ký tài khoản mới
- Đăng nhập với username/password
- JWT Token authentication (24h expiration)
- Phân quyền USER/ADMIN
- Protected routes

**Bảo mật:**
- Password hashing
- JWT-based session management
- Role-based access control (RBAC)

### 4.2 Hệ thống Game

**Tính năng:**
- Tạo phòng chơi mới (PVE/PVP)
- Tham gia phòng đang chờ
- Chơi với AI (3 cấp độ)
- Real-time gameplay qua WebSocket
- Xem lịch sử các ván đấu

### 4.3 Hệ thống Heroes

**Tính năng:**
- Chọn hero trước khi chơi Hero Mode
- Hệ thống Mana (hồi mana mỗi lượt)
- 4 kỹ năng chủ động + 1 kỹ năng bị động
- Cooldown system cho kỹ năng
- Extra turn mechanic (Charge skill)

### 4.4 Hệ thống Shop

**Tính năng:**
- Mua Coin qua VietQR
- Mua Hero cao cấp
- Xem danh sách hero đã sở hữu
- Kiểm tra số dư coin

### 4.5 Trang Profile

**Tính năng:**
- Xem/chỉnh sửa thông tin cá nhân
- Chọn avatar (emoji)
- Xem thống kê: ELO, wins, losses, draws
- Tỷ lệ thắng (win rate)
- Bậc rank với badge
- Lịch sử các ván đấu

### 4.6 Bảng xếp hạng

**Tính năng:**
- Top 30 người chơi
- ELO rating system
- Rank badges (Huyền Thoại, Kim Cương, Vàng...)

### 4.7 Admin Panel

**Tính năng:**
- Quản lý người dùng (ban/unban)
- Quản lý Heroes (CRUD)
- Quản lý Skills
- Quản lý Events
- Xem thống kê hệ thống

---

## 5. Hệ thống Heroes và Kỹ năng

### 5.1 Danh sách Heroes

| Tên | Loại | Bậc | Độ khó | Mana/Turn |
|-----|------|-----|--------|-----------|
| Knight | KNIGHT | FREE | Easy | 2 |
| Mage | MAGE | FREE | Medium | 3 |
| Guardian | GUARDIAN | FREE | Easy | 2 |
| Assassin | ASSASSIN | FREE | Hard | 3 |
| Paladin | PALADIN | RARE | Medium | 3 |
| Necromancer | NECROMANCER | RARE | Hard | 4 |
| Berserker | BERSERKER | EPIC | Medium | 2 |
| Dragon Knight | DRAGON_KNIGHT | EPIC | Hard | 4 |
| Shadow Lord | SHADOW_LORD | LEGENDARY | Very Hard | 3 |
| Holy Priest | PRIEST | RARE | Medium | 3 |

### 5.2 Chi tiết Kỹ năng

#### Knight (Miễn phí - Dễ)
```
Tên: Knight - Hiệp Sĩ
Loại: KNIGHT | Bậc: FREE | Độ khó: Easy
Mana: 2/turn

PASSIVE - Iron Will: Miễn kháng 1 effect mỗi trận
SKILL 1 - Charge (3 mana): Lượt đánh thêm +1
SKILL 2 - Battle Roar (2 mana): Tăng 3 HP
```

#### Mage (Miễn phí - Trung bình)
```
Tên: Mage - Pháp Sư
Loại: MAGE | Bậc: FREE | Độ khó: Medium
Mana: 3/turn

PASSIVE - Arcane Insight: Nhìn thấy 2 ô kề cạnh
SKILL 1 - Frost Bind (2 mana): Đóng băng 2 ô trong 2 lượt
SKILL 2 - Arcane Break (3 mana): Xóa 1 effect
SKILL 3 - Mana Surge (4 mana): +5 mana cho lượt này
```

#### Guardian (Miễn phí - Dễ)
```
Tên: Guardian - Bảo Hộ
Loại: GUARDIAN | Bậc: FREE | Độ khó: Easy
Mana: 2/turn

PASSIVE - Stone Skin: -1 sát thương nhận vào
SKILL 1 - Fortify (2 mana): Tăng 5 HP
SKILL 2 - Shield Wall (3 mana): Tạo lá chắn 3x3 trong 3 lượt
```

#### Assassin (Miễn phí - Khó)
```
Tên: Assassin - Sát Thủ
Loại: ASSASSIN | Bậc: FREE | Độ khó: Hard
Mana: 3/turn

PASSIVE - Shadow Step: Có thể đánh 2 ô liên tiếp
SKILL 1 - Stealth (2 mana): Ẩn 2 lượt, không bị chặn
SKILL 2 - Chaos Mark (3 mana): Đánh dấu, lượt tới gây 2x sát thương
SKILL 3 - Assassinate (5 mana): Xóa 1 quân địch đã đánh dấu
```

### 5.3 Effect System (Hệ thống hiệu ứng)

| Effect | Mô tả | Duration |
|--------|-------|----------|
| FROST | Đóng băng - không đánh được | 2 turns |
| CHAOS_MARK | Đánh dấu - nhận 2x sát thương | Until triggered |
| SHIELD | Khiên bảo vệ - miễn sát thương | 3 turns |
| SHIELD_WALL | Tường lá chắn 3x3 | 3 turns |

---

## 6. Các chế độ chơi

### 6.1 Classic Mode (Cổ điển)

```
Mô tả: Chế độ Caro truyền thống
Board: 15x15
Luật: 5 quân liên tiếp (ngang, dọc, chéo) để thắng
Win Condition: 5
Không có giới hạn lượt
```

### 6.2 Control Mode (Chiếm Vùng)

```
Mô tả: Chiếm vùng lãnh thổ
Board: 15x15
Luật: Tạo chuỗi 3+ quân để chiếm đất
- Chuỗi 3: +1 điểm
- Chuỗi 4: +2 điểm  
- Chuỗi 5: +3 điểm

Territory Target: 20 / 30 / 40 điểm
Max Turns: 30
Ai đạt đủ điểm trước hoặc cao điểm hơn khi hết lượt thì thắng
```

### 6.3 HP Mode (Cuộc Chiến)

```
Mô tả: Chế độ HP - thi đấu sức chịu đựng
Board: 15x15
HP mặc định: 10 mỗi người

Sát thương theo chuỗi:
- Chuỗi 3: -1 HP
- Chuỗi 4: -2 HP
- Chuỗi 5: WIN (thắng ngay lập tức)

HP về 0 = Thua
```

### 6.4 Hero Mode

```
Mô tả: Chế độ chơi với Heroes
Yêu cầu: Chọn Hero trước khi vào game

Đặc điểm:
- Có Mana để sử dụng kỹ năng
- Passive skill hoạt động tự động
- Active skills cần mana để kích hoạt
- Một số skills cho thêm lượt đánh

Có thể kết hợp với: Classic, Control, HP
```

---

## 7. Hệ thống xếp hạng ELO

### 7.1 Công thức ELO

```
K = 32 (cho người mới)
K = 16 (sau 30 games)
Expected Score = 1 / (1 + 10^((OpponentELO - MyELO) / 400))
New ELO = Old ELO + K * (ActualScore - ExpectedScore)
```

### 7.2 Bậc Rank

| Rank | Icon | Điều kiện | Màu sắc |
|------|------|-----------|---------|
| Huyền Thoại | 👑 | #1 | Vàng Gold |
| Kim Cương | 💎 | #2 | Bạc Silver |
| Vàng | 🥇 | #3 | Đồng Bronze |
| Bạch Kim | ⭐ | Top 10 | Xanh dương |
| Vàng | ⭐ | Top 30 | Xanh nhạt |
| Thách Đấu | 🔥 | 1000+ ELO | Cam |

### 7.3 Thống kê User

- **ELO Rating:** Điểm số xếp hạng (bắt đầu từ 1000)
- **Wins:** Số ván thắng
- **Losses:** Số ván thua
- **Draws:** Số ván hòa
- **Win Rate:** (Wins / Total Games) * 100%
- **Streak:** Số ván thắng/thua liên tiếp

---

## 8. API Endpoints

### 8.1 Authentication APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| POST | `/api/auth/register` | Đăng ký | Không |
| POST | `/api/auth/login` | Đăng nhập | Không |
| POST | `/api/auth/logout` | Đăng xuất | Có |

### 8.2 User APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| GET | `/api/users/me` | Lấy thông tin user hiện tại | Có |
| PUT | `/api/users/me` | Cập nhật profile | Có |
| GET | `/api/users/leaderboard` | Bảng xếp hạng | Có |
| GET | `/api/users/{id}` | Lấy thông tin user theo ID | Có |
| GET | `/api/users/search` | Tìm kiếm user | Có |

### 8.3 Game APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| POST | `/api/games` | Tạo game mới | Có |
| GET | `/api/games/{id}` | Lấy thông tin game | Có |
| POST | `/api/games/{id}/join` | Tham gia game | Có |
| POST | `/api/games/{id}/move` | Thực hiện nước đi | Có |
| GET | `/api/games/{id}/state` | Lấy trạng thái game | Có |
| GET | `/api/games/history` | Lịch sử game của user | Có |
| GET | `/api/games/waiting` | Danh sách game đang chờ | Có |
| GET | `/api/games/ai-move` | AI tính nước đi | Có |

### 8.4 Hero APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| GET | `/api/heroes` | Danh sách tất cả heroes | Có |
| GET | `/api/heroes/{id}` | Chi tiết hero | Có |
| GET | `/api/heroes/owned` | Heroes đã sở hữu | Có |

### 8.5 Shop APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| GET | `/api/shop/coins` | Danh sách gói coin | Có |
| POST | `/api/shop/buy-coin` | Mua coin (mock) | Có |
| POST | `/api/shop/buy-hero` | Mua hero | Có |
| GET | `/api/shop/balance` | Kiểm tra số dư | Có |

### 8.6 Admin APIs

| Method | Endpoint | Mô tả | Auth |
|--------|----------|--------|------|
| GET | `/api/admin/users` | Danh sách users | ADMIN |
| PUT | `/api/admin/users/{id}/ban` | Ban user | ADMIN |
| PUT | `/api/admin/users/{id}/unban` | Unban user | ADMIN |
| GET | `/api/admin/heroes` | CRUD Heroes | ADMIN |
| POST | `/api/admin/heroes` | Tạo hero | ADMIN |
| PUT | `/api/admin/heroes/{id}` | Cập nhật hero | ADMIN |
| DELETE | `/api/admin/heroes/{id}` | Xóa hero | ADMIN |

### 8.7 WebSocket Endpoints

```
STOMP Endpoint: /ws
Game Topic: /topic/game/{gameId}
User Queue: /queue/user/{userId}

Messages:
- GAME_STATE: Cập nhật trạng thái game
- MOVE_MADE: Có người đánh
- GAME_OVER: Game kết thúc
- PLAYER_JOINED: Có người tham gia
```

---

## 9. Database Schema

### 9.1 Bảng Users

```sql
CREATE TABLE users (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    avatar_url VARCHAR(500),
    role VARCHAR(20) DEFAULT 'USER',
    status VARCHAR(20) DEFAULT 'ACTIVE',
    coin_balance INT DEFAULT 0,
    login_streak INT DEFAULT 0,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### 9.2 Bảng Games

```sql
CREATE TABLE games (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    player1_id BIGINT,
    player2_id BIGINT,
    game_mode VARCHAR(20),
    ai_difficulty VARCHAR(20),
    board_size INT DEFAULT 15,
    win_condition INT DEFAULT 5,
    game_type VARCHAR(20),
    player1_territory INT DEFAULT 0,
    player2_territory INT DEFAULT 0,
    player1_hp INT DEFAULT 10,
    player2_hp INT DEFAULT 10,
    territory_target INT DEFAULT 20,
    max_turns INT DEFAULT 30,
    use_hero_mode BOOLEAN DEFAULT FALSE,
    player1_hero_id BIGINT,
    player2_hero_id BIGINT,
    current_turn BIGINT,
    status VARCHAR(20),
    result VARCHAR(20),
    board_state TEXT,
    territory_state TEXT,
    effects_state TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### 9.3 Bảng Heroes

```sql
CREATE TABLE heroes (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) UNIQUE NOT NULL,
    display_name VARCHAR(100),
    description TEXT,
    lore_text TEXT,
    hero_type VARCHAR(50),
    hero_tier VARCHAR(20),
    icon_emoji VARCHAR(10),
    portrait_url VARCHAR(500),
    base_mana INT DEFAULT 0,
    max_mana INT DEFAULT 5,
    mana_per_turn INT DEFAULT 2,
    passive_description TEXT,
    strengths TEXT,
    weaknesses TEXT,
    playstyle VARCHAR(100),
    difficulty VARCHAR(20),
    coin_price INT DEFAULT 0,
    created_at TIMESTAMP
);
```

### 9.4 Bảng Skills

```sql
CREATE TABLE skills (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    hero_id BIGINT,
    name VARCHAR(50),
    display_name VARCHAR(100),
    description TEXT,
    mana_cost INT,
    cooldown INT,
    skill_type VARCHAR(20),
    effect_type VARCHAR(50),
    effect_value INT,
    duration INT,
    FOREIGN KEY (hero_id) REFERENCES heroes(id)
);
```

### 9.5 Bảng Player Heroes

```sql
CREATE TABLE player_heroes (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT,
    hero_id BIGINT,
    is_owned BOOLEAN DEFAULT FALSE,
    purchased_at TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (hero_id) REFERENCES heroes(id),
    UNIQUE(user_id, hero_id)
);
```

### 9.6 Bảng Elo Ratings

```sql
CREATE TABLE elo_ratings (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT UNIQUE,
    rating INT DEFAULT 1000,
    wins INT DEFAULT 0,
    losses INT DEFAULT 0,
    draws INT DEFAULT 0,
    games_played INT DEFAULT 0,
    current_streak INT DEFAULT 0,
    best_streak INT DEFAULT 0,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### 9.7 Các bảng khác

- **moves** - Lưu các nước đi trong game
- **coin_packages** - Gói coin trong shop
- **payments** - Lịch sử thanh toán
- **friends** - Hệ thống bạn bè
- **events** - Sự kiện trong game

---

## 10. Cách chạy dự án

### 10.1 Yêu cầu hệ thống

```
- Java 17+
- Maven 3.6+
- Node.js 18+
- npm 8+
```

### 10.2 Chạy Backend (Spring Boot)

```bash
# Di chuyển vào thư mục backend
cd backend

# Chạy với Maven
mvn spring-boot:run

# Hoặc build và chạy JAR
mvn clean package
java -jar target/backend-0.0.1-SNAPSHOT.jar
```

**Backend sẽ chạy tại:** http://localhost:8080

### 10.3 Chạy Frontend (React + Vite)

```bash
# Di chuyển vào thư mục frontend
cd frontend

# Cài đặt dependencies
npm install

# Chạy development server
npm run dev
```

**Frontend sẽ chạy tại:** http://localhost:5173

### 10.4 Database

- SQLite database file: `backend/caro.db`
- Auto-created on first run
- Initial data (heroes) loaded from `data.sql`

### 10.5 Default Admin Account

```
Username: admin
Password: admin123
```

---

## 11. Hướng dẫn sử dụng

### 11.1 Đăng ký và Đăng nhập

1. Truy cập trang chủ (Landing Page)
2. Click "Đăng ký" để tạo tài khoản mới
3. Điền thông tin: Username, Email, Password
4. Click "Đăng nhập" để vào Lobby

### 11.2 Tạo và tham gia Game

**Tạo Game mới:**
1. Từ Lobby, chọn chế độ: PVE (vs AI) hoặc PVP (vs người)
2. Chọn loại game: Classic / Control / HP
3. Nếu PVE, chọn độ khó AI
4. Nếu Control, chọn mục tiêu điểm (20/30/40)
5. Bật/tắt Hero Mode
6. Click "Tạo Game"
7. Nếu PVP, đợi người khác tham gia

**Tham gia Game:**
1. Từ Lobby, xem danh sách game đang chờ
2. Click "Tham gia" vào phòng phù hợp

### 11.3 Chơi Game

1. **Classic Mode:**
   - Click vào ô trống để đánh
   - Tạo 5 quân liên tiếp để thắng

2. **Control Mode:**
   - Tạo chuỗi 3+ quân để chiếm đất
   - Đạt đủ điểm Territory Target để thắng

3. **HP Mode:**
   - Tạo chuỗi gây sát thương lên HP đối thủ
   - Giảm HP đối thủ về 0 để thắng

### 11.4 Sử dụng Kỹ năng Hero

1. Khi chọn Hero Mode, mở **Skill Panel** bên phải
2. Kiểm tra **Mana Bar** - cần đủ mana để dùng skill
3. Click vào skill để kích hoạt (nếu đủ mana và không cooldown)
4. Một số skills cần chọn ô mục tiêu
5. Passive skill hoạt động tự động

### 11.5 Mua Hero

1. Truy cập **Cửa hàng** từ Lobby
2. Chọn tab "Hero Cao Cấp"
3. Click "Mua" trên hero mong muốn
4. Xác nhận thanh toán (sử dụng coin)

### 11.6 Xem Profile

1. Click vào avatar/profile từ Navbar
2. Xem thống kê: ELO, Win Rate, Rank
3. Xem lịch sử các ván đấu
4. Chỉnh sửa thông tin cá nhân

---

## Phụ lục: Cấu hình ứng dụng

### application.yaml (Backend)

```yaml
server:
  port: 8080

spring:
  datasource:
    url: jdbc:sqlite:caro.db
    driver-class-name: org.sqlite.JDBC
  jpa:
    hibernate:
      ddl-auto: update
    database-platform: org.hibernate.community.dialect.SQLiteDialect
    show-sql: false

app:
  jwt:
    secret: your-secret-key-min-256-bits
    expiration: 86400000  # 24 hours

logging:
  level:
    com.example.backend: INFO
```

---

## Tác giả

Dự án được phát triển bởi nhóm phát triển Game Caro Kingdoms.

## Giấy phép

MIT License
