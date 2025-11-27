# ClgBooksAI Bot - Deployment Guide

## Deploy to Railway (Recommended - Easiest Free Option)

### Step 1: Prepare Your App
Your app is ready! No additional changes needed.

### Step 2: Sign Up on Railway
1. Go to https://railway.app
2. Click "Start Project"
3. Sign up with GitHub (easiest method)

### Step 3: Deploy from GitHub
1. Click "Deploy from GitHub"
2. Connect your GitHub account
3. Select your repository
4. Railway will auto-detect it's a Node.js project
5. Click "Deploy"

### Step 4: Set Environment Variables (if needed)
1. Go to your Railway project
2. Click "Variables"
3. Add `NODE_ENV=production`
4. Railway will redeploy automatically

### Step 5: Get Your Live URL
- Once deployed, Railway gives you a live URL
- Your app will be accessible at that URL
- It auto-updates when you push to GitHub

---

## Alternative: Deploy to Render
If you prefer Render:

1. Go to https://render.com
2. Click "New Web Service"
3. Connect your GitHub repo
4. Set build command: `npm run build`
5. Set start command: `npm start`
6. Deploy!

---

## Testing Your Live App

**Admin Login:**
- Username: `Avishkar`
- Password: `Avishkar2007`

**Test User Signup:**
- Use 9-digit MIS NO. (e.g., 123456789)
- Email, mobile, password matching

---

## Notes
- Your app uses in-memory storage (no database needed)
- Data resets when the server restarts
- For persistent storage later, add a database

---

## Need Help?
- Railway Docs: https://docs.railway.app
- Render Docs: https://render.com/docs
