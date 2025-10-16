# Environment Configuration

This project supports multiple environments for different stages of development and deployment.

## Environment Files

- `.env.local` - Local development (loaded by Next.js automatically)
- `.env.dev` - Development environment settings
- `.env.qa` - QA/Staging environment settings
- `.env.prod` - Production environment settings
- `.env.example` - Template file with all available variables

## Usage

### Local Development

```bash
# Copy the example file to create your local environment
npm run env:setup

# Then edit .env.local with your local settings
# Run development server (uses .env.local automatically)
npm run dev
```

### Environment-specific builds

```bash
# Build for QA environment
npm run build:qa

# Build for Production
npm run build:prod

# Start with specific environment
npm run start:qa
npm run start:prod
```

### Debug Mode

```bash
# Start with Node.js inspector for debugging
npm run dev:debug
```

## Environment Variables

| Variable              | Description                    | Required | Default                   |
| --------------------- | ------------------------------ | -------- | ------------------------- |
| `NODE_ENV`            | Environment name               | Yes      | development               |
| `DATABASE_URL`        | Database connection string     | Yes      | -                         |
| `NEXTAUTH_SECRET`     | Authentication secret          | Yes      | -                         |
| `NEXTAUTH_URL`        | Authentication base URL        | Yes      | http://localhost:3000     |
| `NEXT_PUBLIC_API_URL` | API base URL                   | Yes      | http://localhost:3000/api |
| `DEBUG`               | Enable debug logging           | No       | true                      |
| `LOG_LEVEL`           | Logging level                  | No       | debug                     |
| `ENABLE_COMPRESSION`  | Enable response compression    | No       | true                      |
| `CDN_URL`             | CDN base URL for static assets | No       | -                         |

## Deployment

1. Set up your deployment platform (Vercel, Netlify, etc.) with the appropriate environment variables
2. Use the `.env.{environment}` files as references for what variables to set
3. Never commit actual `.env` files to version control

## Security Notes

- Keep production secrets secure and rotate them regularly
- Use different secrets for each environment
- Never log sensitive information in production
