# OpenHandle - Community-Governed Instagram

🚀 **Live Demo**: [https://openhandle22.github.io/OpenHandle/](https://openhandle22.github.io/OpenHandle/) _(pending deployment)_

A transparent, community-governed system for controlling an Instagram account. Built with vanilla JavaScript and Supabase.

## 🎯 Core Principles

- **Zero Cost**: Runs entirely on free tiers (Supabase + GitHub Pages)
- **Transparent by Default**: All decisions and actions are publicly logged
- **Community-Driven**: Members vote, admin executes
- **Open Source**: Full transparency in code and governance

## ✨ Features

### For Members
- 🗳️ **Vote on Proposals** - Vote for posts, stories, and comments
- 📝 **Submit Proposals** - Suggest content with media URLs  
- 📊 **Real-time Updates** - See vote counts update live
- 📜 **Full Transparency** - View complete action history

### For Admins
- 🔄 **Cycle Management** - Create and manage voting cycles
- ✅ **Execute Decisions** - Implement community-approved proposals
- 🚫 **Veto Power** - Override decisions with public reasoning
- 📋 **Action Logging** - All admin actions are permanently recorded

## 🛠️ Tech Stack

- **Frontend**: Vanilla JavaScript (ES6 modules)
- **Backend**: Supabase (PostgreSQL + Auth + RLS)
- **Hosting**: GitHub Pages
- **Styling**: Custom glassmorphic CSS design system

## 📁 Project Structure

```
OpenHandle/
├── index.html          # Main application page
├── history.html        # Action log history page
├── css/
│   └── styles.css      # Complete design system
├── js/
│   ├── config.js       # Supabase configuration
│   ├── auth.js         # Google OAuth authentication
│   ├── cycles.js       # Voting cycle management
│   ├── proposals.js    # Proposal submission & display
│   ├── votes.js        # Voting functionality
│   ├── admin.js        # Admin panel & actions
│   ├── history.js      # Action log history
│   └── ui.js           # UI utilities & components
└── database_init.sql   # Database schema & setup
```

## 🚀 Quick Start

### Prerequisites
- Supabase account (free tier)
- Google OAuth credentials

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/openhandle22/OpenHandle.git
   cd OpenHandle
   ```

2. **Configure Supabase**
   - Follow instructions in `SETUP.md`
   - Run `database_init.sql` in Supabase SQL Editor
   - Copy your Supabase URL and anon key to `js/config.js`

3. **Run locally**
   ```bash
   python3 -m http.server 8000
   # Visit http://localhost:8000
   ```

## 📚 Documentation

- [`SETUP.md`](SETUP.md) - Database setup guide
- [`DEPLOYMENT.md`](DEPLOYMENT.md) - GitHub Pages deployment guide
- [`STATE_MACHINE.md`](STATE_MACHINE.md) - Proposal lifecycle documentation
- [`Plan.md`](Plan.md) - Detailed architecture and design decisions

## 🎨 Features Implemented

✅ Google OAuth authentication  
✅ Real-time proposal voting  
✅ Smart media URL detection (Drive, Imgur, ImgBB, Instagram)  
✅ Rate limiting & validation  
✅ Admin veto system  
✅ Complete action logging  
✅ Responsive glassmorphic UI  
✅ Action history page with filters  

## 🔒 Security

- Row Level Security (RLS) policies on all tables
- Google OAuth for authentication
- Admin-only actions verified server-side
- No shared credentials - admin executes decisions manually

## 📖 How It Works

1. **Community Proposes** - Members submit proposals during active voting cycles
2. **Community Votes** - All members can vote on proposals (1 vote per proposal)
3. **Cycle Ends** - Voting closes automatically at the end of the cycle
4. **Admin Reviews** - Admin reviews winning proposals
5. **Admin Executes** - Admin manually posts to Instagram and logs proof
6. **Full Transparency** - All actions are publicly recorded

## 🤝 Contributing

This is an experimental governance project. Contributions welcome!

## 📜 License

MIT License - See LICENSE file for details

## 🔗 Links

- **GitHub**: https://github.com/openhandle22/OpenHandle
- **Live Demo**: _(Enable GitHub Pages in repository settings)_

---

**Note**: This is an experimental social governance project. Use at your own discretion.
