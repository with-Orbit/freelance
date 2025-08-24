# Discord Freelance Marketplace Bot

A complete, production-ready Discord bot for managing a freelance marketplace with Stripe payment integration, milestone-based orders, and comprehensive staff management.

## 🚀 Features

### Core Functionality
- **User Management**: Role-based access control with automatic client tier upgrades
- **Freelancer Listings**: Create, edit, and manage service listings with staff approval
- **Order System**: Milestone-based orders with client approval workflow
- **Payment Processing**: Stripe integration with automatic fee calculation ($0.79 + 3%)
- **Review System**: Mandatory reviews with optional toggle for freelancers
- **Dispute Resolution**: Built-in dispute handling for staff
- **Analytics**: Weekly/monthly reports for founders and staff

### User Roles
- **Founder**: Full access, analytics, system configuration
- **Admin**: Staff management, dispute resolution, listing approvals
- **Reviewer**: Listing and application reviews
- **Intern**: Basic staff functions
- **Freelancer**: Create listings, manage orders, complete milestones
- **Client I-IV**: Automatic tier upgrades based on spend ($100, $1K, $5K, $10K)
- **Member**: Basic marketplace access

### Order Workflow
1. Client creates order with freelancer
2. Order is milestone-based (mandatory)
3. Freelancer completes milestones
4. Client approves/rejects each milestone
5. Payment processed via Stripe upon approval
6. Order completion triggers mandatory review

## 🏗️ Architecture

### Tech Stack
- **Runtime**: Node.js 18+ with TypeScript
- **Discord API**: Discord.js v14
- **Database**: SQLite with Prisma ORM
- **Payments**: Stripe API with webhook handling
- **Logging**: Winston with file and console output
- **Web Server**: Express.js for Stripe webhooks

### File Structure
```
src/
├── client/           # Discord bot client
│   ├── bot.ts       # Main bot class
│   ├── commands/    # Slash command handlers
│   └── events/      # Discord event handlers
├── config/          # Configuration management
├── services/        # Business logic services
├── types/           # TypeScript type definitions
├── utils/           # Utility functions
├── webhooks/        # Stripe webhook server
└── index.ts         # Application entry point
```

## 🛠️ Setup Instructions

### Prerequisites
- Node.js 18+ installed
- SQLite (included with Node.js)
- Discord bot token and application
- Stripe account with API keys

### 1. Clone and Install
```bash
git clone <repository-url>
cd discord-freelance-marketplace-bot
npm install
```

### 2. Environment Configuration
Copy `env.example` to `.env` and fill in your values:

```env
# Discord Bot Configuration
DISCORD_TOKEN=your_discord_bot_token_here
DISCORD_CLIENT_ID=your_discord_client_id_here
DISCORD_GUILD_ID=your_discord_guild_id_here

# Database Configuration (SQLite - optional, defaults to ./dev.db)
DATABASE_URL="file:./dev.db"

# Stripe Configuration
STRIPE_SECRET_KEY=sk_test_your_stripe_secret_key_here
STRIPE_WEBHOOK_SECRET=whsec_your_webhook_secret_here
STRIPE_PUBLISHABLE_KEY=pk_test_your_stripe_publishable_key_here

# Bot Configuration
FOUNDER_ID=your_discord_user_id_here
BOT_PREFIX=!

# Webhook Configuration
WEBHOOK_PORT=3000
WEBHOOK_URL=https://your-domain.com/webhook
```

### 3. Database Setup
```bash
# Generate Prisma client
npm run db:generate

# Run database migrations (creates SQLite database)
npm run db:migrate

# (Optional) Seed with sample data
npm run db:seed
```

### 4. Discord Bot Setup
1. Create a Discord application at [Discord Developer Portal](https://discord.com/developers/applications)
2. Create a bot and copy the token
3. Enable required intents (Guilds, Messages, Members, Message Content)
4. Invite bot to your server with appropriate permissions

### 5. Stripe Setup
1. Create a Stripe account and get API keys
2. Set up webhook endpoint pointing to your bot's `/webhook` route
3. Configure webhook events: `payment_intent.succeeded`, `payment_intent.payment_failed`

### 6. Run the Bot
```bash
# Development mode
npm run dev

# Production build
npm run build
npm start
```

## 📋 Available Commands

### Configuration Commands
- `/set channel [function] [channel]` - Set bot channels (Admin only)
- `/set config [key] [value]` - Set configuration values (Admin only)

### User Commands
- `/profile view` - View your profile
- `/profile edit` - Edit profile information

### Freelancer Commands
- `/listing create` - Create new service listing
- `/listing list` - View your listings
- `/listing submit [id]` - Submit listing for approval
- `/listing edit [id] [field] [value]` - Edit listing details

### Staff Commands
- `/approve listing [id]` - Approve freelancer listing
- `/reject listing [id] [reason]` - Reject listing with reason
- `/analytics weekly` - Generate weekly analytics report

## 🔧 Configuration

### Channel Setup
Use `/set channel` to configure:
- `marketplace` - Where approved listings are posted
- `reviews` - Review submissions and responses
- `disputes` - Dispute handling and resolution
- `logs` - Bot activity and audit logs
- `applications` - Freelancer applications
- `analytics` - Analytics reports

### Bot Settings
- `auto_approve_listings` - Auto-approve listings (true/false)
- `auto_upgrade_clients` - Auto-upgrade client tiers (true/false)
- `review_required_default` - Default review requirement (true/false)
- `max_listings_per_user` - Maximum listings per freelancer
- `min_order_amount` - Minimum order amount in USD
- `max_order_amount` - Maximum order amount in USD

## 💰 Payment System

### Fee Structure
- **Fixed Fee**: $0.79 per transaction
- **Percentage Fee**: 3% of transaction amount
- **Total Fee**: $0.79 + (amount × 0.03)

### Payment Flow
1. Client approves milestone
2. System creates Stripe payment intent
3. Client completes payment
4. Stripe webhook confirms payment
5. System marks invoice as paid
6. Freelancer earnings updated

## 📊 Analytics

### Weekly Reports (Founder Only)
- Total orders and revenue
- Dispute statistics
- Top performing freelancers
- User growth metrics
- Category breakdown

### Revenue Tracking
- Transaction fees collected
- Net revenue calculations
- Revenue by service category
- Payment success rates

## 🚀 Deployment

### Local Development
```bash
npm run dev          # Run with ts-node
npm run watch        # Watch mode with auto-rebuild
```

### Production Deployment
```bash
npm run build        # Build TypeScript
npm start           # Run production build
```

### Hosting Platforms
- **Railway**: Easy deployment with PostgreSQL (change schema.prisma back to postgresql)
- **Heroku**: Traditional hosting with add-ons
- **DigitalOcean**: VPS with manual setup
- **AWS/GCP**: Enterprise-grade hosting

### Environment Variables
Ensure all required environment variables are set in your hosting platform's dashboard.

**Note**: For production deployment, change `schema.prisma` back to `postgresql` provider and set `DATABASE_URL` environment variable.

## 🔒 Security Features

- **Webhook Verification**: Stripe signature verification
- **Role-based Access**: Discord role permissions
- **Input Validation**: Comprehensive data validation
- **Audit Logging**: All actions logged for transparency
- **Rate Limiting**: Built-in Discord rate limiting

## 🐛 Troubleshooting

### Common Issues
1. **Bot not responding**: Check token and permissions
2. **Database connection failed**: Verify write permissions and check if dev.db file was created
3. **Stripe webhook errors**: Check webhook secret and endpoint URL
4. **Commands not working**: Ensure bot has proper Discord permissions

### Logs
- Check `logs/combined.log` for general activity
- Check `logs/error.log` for error details
- Console output in development mode

### Support
- Check Discord.js documentation for API issues
- Verify Prisma schema and migrations
- Test Stripe webhook endpoint separately

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Make changes with proper TypeScript types
4. Add tests for new functionality
5. Submit pull request

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

This bot was generated using AI assistance to create a comprehensive, production-ready Discord freelance marketplace solution. The architecture follows modern Node.js best practices with TypeScript, Prisma ORM, and Discord.js v14.

---

**Note**: This is a production-ready bot with comprehensive error handling, logging, and security features. Always test thoroughly in a development environment before deploying to production.
