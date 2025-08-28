Use this guide to receive and send emails as **yourname@yumoo.co** inside your personal Gmail account.

---

## What you need
- Your **Gmail address** (the inbox you already use)
- Your **phone** for Google 2‑Step Verification (2FA)

---

## Step 1 — Forwarding is set up for you ✅
IT has added an email route so any mail sent to **yourname@yumoo.co** forwards to your Gmail.

### 🔎 IMPORTANT: Verify your forwarding address (Cloudflare)
After IT adds your route, you’ll receive an email from **Cloudflare** asking you to **Verify your forwarding address**.
1. Open the verification email in your Gmail inbox.
2. Click **Verify email address**.
3. If you don’t see it, check **Spam/Promotions**. If nothing arrives within ~5 minutes, ping IT to resend the verification.

Once verified, forwarding becomes active and new messages to **yourname@yumoo.co** will arrive in your Gmail.

---

## Step 2 — Turn on Google 2‑Step Verification (2FA)
App Passwords only work after you enable 2FA on your Google account.
1. Go to **[myaccount.google.com/security](myaccount.google.com/security)**.
2. Under **Signing in to Google**, click **2‑Step Verification** → **Get Started**.
3. Follow the prompts. Recommended methods:
   - **Google Prompt** on your phone (easiest), or
   - **Authenticator app** (Google Authenticator / Authy), or
   - **SMS** (works but less secure)

When finished, 2FA is enabled.

---

## Step 3 — Generate a Google App Password
You’ll use this special password in Gmail’s “Send mail as” setup (do **not** use your normal Google password).
1. Go to **[myaccount.google.com/apppasswords](myaccount.google.com/apppasswords)** (available only after 2FA is on).
2. If asked, sign in again.
3. **Select app:** choose **Mail**.
4. **Select device:** choose **Other (Custom name)** → enter `yumoo-smtp`.
5. Click **Generate**.
6. Copy the **16‑character App Password** (example: `abcd efgh ijkl mnop`). Save it — Google shows it only once.

---

## Step 4 — Add yourname@yumoo.co in Gmail (Send mail as)
1. Open Gmail → **Settings (⚙)** → **See all settings** → **Accounts and Import**.
2. Under **Send mail as**, click **Add another email address**.
3. Enter:
   - **Name:** Your Name (as you want recipients to see it)
   - **Email:** `yourname@yumoo.co`
4. **Uncheck** **Treat as an alias** (recommended for separate identity and reply handling).
5. Click **Next** and enter these **SMTP settings**:
   - **SMTP server:** `smtp.gmail.com`
   - **Port:** `587`
   - **Username:** *your Gmail address* (the one you sign in with)
   - **Password:** *the 16‑character App Password* from Step 3
   - **Secure connection:** **TLS** (STARTTLS)
   > (Alternative: Port **465** with **SSL** also works.)
6. Click **Add Account**.
7. Gmail will send a **verification email** to `yourname@yumoo.co` (which forwards to your Gmail). Open the email and click **Confirm**.

When verified, you can choose **From: yourname@yumoo.co** when composing emails.

---

## Step 5 — Test it
1. Compose a new email in Gmail and click the **From** address to select **yourname@yumoo.co**.
2. Send to a non‑Gmail address (e.g., Outlook/Yahoo) and confirm it arrives.
3. Reply from that inbox and confirm the reply comes back to your Gmail.

---

## Quick troubleshooting
- **Didn’t get the Cloudflare verification?** Check Spam/Promotions, then ask IT to **resend the verification** for your route.
- **“Couldn’t sign in to server” in Step 4?** Ensure you used the **App Password** (not your normal Google password), the **SMTP server** is `smtp.gmail.com`, and **Port 587 (TLS)**.
- **No “From” dropdown when composing?** Click the **From** line in the composer; if hidden, go to **Settings → Accounts and Import** and confirm the address shows under **Send mail as**.
- **Replies not from the address you expect?** In **Settings → Accounts and Import**, adjust **When replying to a message** and/or whether **Treat as an alias** is checked for your preference.

---

**You’re all set!** If you run into issues, screenshot the error and send it to IT.
