# Insighta Labs+ Stage 3

A comprehensive internal analytics platform with CLI, web portal, and backend API featuring OAuth authentication, role-based access control, and profile management capabilities.

## Project Overview

Insighta Labs+ is a production-grade internal analytics platform designed for managing and analyzing profile data. The system consists of three main components:

- **Backend API** - Node.js/Express REST API with PostgreSQL database
- **CLI Tool** - Command-line interface for automation and scripting
- **Web Portal** - React-based web interface for interactive use

The platform demonstrates enterprise-grade patterns including OAuth + PKCE authentication, RBAC, rate limiting, logging, and token rotation.

## Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Web Portal    │    │      CLI        │    │   Mobile/App    │
│   (React)       │    │   (Node.js)     │    │   (Future)      │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────┴─────────────┐
                    │      Backend API          │
                    │   (Express + PostgreSQL)  │
                    └─────────────────────────────┘
```

### Backend
- **Framework**: Express.js with PostgreSQL
- **Authentication**: OAuth 2.0 + PKCE flow
- **Security**: CSRF protection, rate limiting, input validation
- **Features**: Profile CRUD, search, export, user management

### CLI
- **Technology**: Node.js with Commander.js
- **Authentication**: PKCE flow with local callback server
- **Features**: Profile management, search, export, JSON output mode
- **Storage**: Local credential storage in `~/.insighta/`

### Web Portal
- **Framework**: React with Vite
- **Authentication**: HTTP-only cookies with CSRF protection
- **Features**: Dashboard, profile management, search, account settings
- **UX**: Role-aware UI, loading states, error handling

## Features

### Authentication & Security
- ✅ OAuth 2.0 + PKCE authentication flow
- ✅ Role-based access control (Admin/Analyst)
- ✅ Automatic token refresh and rotation
- ✅ CSRF protection for web requests
- ✅ Rate limiting with cooldown periods
- ✅ Secure token storage (HTTP-only cookies for web, local file for CLI)

### Profile Management
- ✅ Create, read, update, delete profiles
- ✅ Advanced filtering (gender, age, country, etc.)
- ✅ Natural language search capabilities
- ✅ CSV export with filtering support
- ✅ Pagination and sorting

### User Experience
- ✅ Professional internal tool UI design
- ✅ Loading states and error handling
- ✅ Role-aware interface (admin features hidden for analysts)
- ✅ Responsive design and accessibility
- ✅ Consistent terminology across all interfaces

### Developer Experience
- ✅ Comprehensive CLI with `--json` output mode
- ✅ RESTful API with versioning
- ✅ Structured logging and error handling
- ✅ Environment-based configuration
- ✅ Railway deployment ready

## Repository Structure

```
Insighta-labs/
├── backend/                 # Node.js/Express API
│   ├── src/
│   │   ├── controllers/     # Route handlers
│   │   ├── middleware/      # Auth, validation, logging
│   │   ├── models/          # Database models
│   │   ├── routes/          # API routes
│   │   └── utils/           # Helper functions
│   ├── migrations/          # Database migrations
│   ├── tests/              # Backend tests
│   └── package.json
├── cli/                    # Command-line interface
│   ├── src/
│   │   ├── services/       # API client, auth
│   │   ├── utils/          # Helpers, formatting
│   │   └── index.js        # CLI entry point
│   └── package.json
├── web/                    # React web portal
│   ├── src/
│   │   ├── components/     # Reusable components
│   │   ├── pages/          # Page components
│   │   ├── services/       # API client, auth
│   │   └── hooks/          # Custom React hooks
│   └── package.json
└── README.md
```

## Authentication Flow

### CLI PKCE Flow
1. CLI initiates OAuth login with PKCE
2. Local HTTP server handles OAuth callback
3. Tokens stored securely in `~/.insighta/credentials.json`
4. Automatic token refresh on API calls
5. Local session management with logout capability

### Web OAuth Flow
1. Redirect to GitHub OAuth authorization
2. Handle callback with authorization code
3. Exchange code for access/refresh tokens
4. Store tokens in HTTP-only cookies
5. Automatic token refresh via API middleware
6. CSRF protection for all authenticated requests

## Role System

### Admin Role
- Create and delete profiles
- Access all profile data
- Export functionality
- Full dashboard visibility

### Analyst Role
- View and search profiles
- Read-only access to profile data
- Limited dashboard metrics
- No create/delete capabilities

## Running Locally

### Prerequisites
- Node.js 18+
- PostgreSQL 14+
- GitHub OAuth App (for authentication)

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Configure .env with database and GitHub OAuth settings
npm run migrate
npm start
```

### CLI Setup
```bash
cd cli
npm install
npm link
insighta login
```

### Web Portal Setup
```bash
cd web
npm install
cp .env.example .env
# Configure .env with backend URL
npm run dev
```

## Environment Variables

### Backend (.env)
```env
# Database
DATABASE_URL=postgresql://user:pass@localhost:5432/insighta

# OAuth
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
OAUTH_REDIRECT_URI=http://localhost:3000/auth/callback

# Session
SESSION_SECRET=your_session_secret
JWT_SECRET=your_jwt_secret

# API
API_BASE_URL=http://localhost:3000
API_VERSION=v1

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

### Web (.env)
```env
VITE_API_BASE_URL=http://localhost:3000
VITE_API_VERSION=v1
```

### CLI
No environment variables required. Uses `~/.insighta/` for configuration.

## Deployment

### Railway Deployment
The system is designed for Railway deployment:

1. **Backend**: Connects to Railway PostgreSQL
2. **Web**: Static site served from Railway
3. **CLI**: Distributed via npm

#### Backend Deployment
```bash
# Connect Railway to GitHub repository
# Set environment variables in Railway dashboard
# Railway automatically runs migrations on deploy
```

#### Web Deployment
```bash
# Build and deploy to Railway
cd web
npm run build
# Deploy dist/ folder to Railway static hosting
```

#### CLI Distribution
```bash
# Publish to npm
cd cli
npm publish
```

## Demo Flow

### CLI Demo
```bash
# Authentication
insighta login
insighta whoami

# Profile Management
insighta profiles list
insighta profiles create --name "John Doe"
insighta profiles get 123
insighta profiles search "young females from Canada"
insighta profiles export --format csv

# JSON Output
insighta profiles list --json | jq '.data | length'
```

### Web Portal Demo
1. Navigate to web portal
2. Click "Login with GitHub"
3. View dashboard with metrics cards
4. Browse profiles with filters
5. Test natural language search
6. Export filtered data
7. View account information

### API Demo
```bash
# Authentication (via web portal)
curl -X GET "http://localhost:3000/api/profiles" \
  -H "Cookie: session=..."

# Profile endpoints
curl -X GET "http://localhost:3000/api/profiles?page=1&limit=10"
curl -X GET "http://localhost:3000/api/profiles/search?q=young%20females"
curl -X GET "http://localhost:3000/api/profiles/export?format=csv"
```

## API Versioning

The API uses version headers for compatibility:
- Current version: `v1`
- Version header: `X-API-Version: v1`
- Backward compatibility maintained within major versions

## Rate Limiting

- **Window**: 15 minutes
- **Requests**: 100 per window per user
- **Cooldown**: Visual feedback in UI during rate limit periods
- **Headers**: `Retry-After` header included in rate limit responses

## Logging

Structured logging with:
- Request/response logging
- Authentication events
- Error tracking
- Performance metrics
- Security events (failed auth, rate limits)

## Testing

### Backend Tests
```bash
cd backend
npm test                # Unit tests
npm run test:integration  # Integration tests
npm run test:e2e        # End-to-end tests
```

### CLI Tests
```bash
cd cli
npm test                # CLI command tests
npm run test:integration  # API integration tests
```

### Web Tests
```bash
cd web
npm test                # Component tests
npm run test:e2e        # Cypress e2e tests
```

## Security Considerations

- **OAuth PKCE**: Prevents authorization code interception
- **CSRF Protection**: Prevents cross-site request forgery
- **Rate Limiting**: Prevents API abuse
- **Input Validation**: Prevents injection attacks
- **Secure Headers**: HSTS, CSP, and other security headers
- **Token Rotation**: Minimizes token exposure window

## Performance

- **Database Indexing**: Optimized for common queries
- **Pagination**: Prevents large result sets
- **Caching**: Strategic caching for frequently accessed data
- **CDN Ready**: Static assets optimized for CDN delivery

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make changes with tests
4. Ensure all tests pass
5. Submit a pull request

## License

ISC License - see LICENSE file for details.
