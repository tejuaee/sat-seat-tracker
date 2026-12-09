# SAT seat tracker

Checks College Board's public test center search every minute and emails
you when a test center in Ulaanbaatar gets a seat for the SAT on 6 March 2027.

## Setup

1. **Create a repository.** On GitHub, create a new **public** repository
   (public repositories get free unlimited Actions minutes) and upload
   everything in this folder, keeping the `.github/workflows/` folder path.
2. **Create a Gmail app password.** Turn on 2-Step Verification in your Google
   account, then open https://myaccount.google.com/apppasswords and create an
   app password. Google shows a 16-character code once.
3. **Add two secrets.** In the repository: Settings → Secrets and variables →
   Actions → New repository secret.
   - `GMAIL_ADDRESS`: your Gmail address
   - `GMAIL_APP_PASSWORD`: the 16-character code
   - `ALERT_TO` (optional): where alerts go, if not just the address above.
     For several people, separate addresses with commas:
     `first@gmail.com, second@gmail.com`
4. **Send a test email.** Actions tab → "Check SAT seats" → Run workflow →
   tick "Send a test email" → Run. You should get an email titled
   "SAT seat open: TEST".
5. **Make the alert loud.** In Gmail, create a filter for subject
   `SAT seat open`, star it and apply a label, then turn on phone
   notifications for that label.

6. **Optional: urgent iPhone/Mac alerts.** Install Pushover
   (https://pushover.net, free 30-day trial, then a one-time purchase per
   platform) on your iPhone and/or Mac and sign in. Copy your **User Key**
   from the Pushover website, then create an application there
   (Your Applications → Create an Application) and copy its **API Token**.
   Add them as secrets `PUSHOVER_USER_KEY` and `PUSHOVER_APP_TOKEN`.
   In the Pushover app's settings, turn on **Critical Alerts** so seat
   alerts ring through Focus and silent mode. Alerts repeat every minute
   for an hour until you acknowledge them.

After that it runs on its own. Each run is listed in the Actions tab.

## How it behaves

- You get one email when a center changes from full to available, not one
  every minute while it stays open.
- `state.json` stores the last result. The workflow commits it when something
  changes, and once a week so GitHub keeps the schedule active.
- GitHub can only start a scheduled run every 5 minutes, so each run stays
  up for about 20 minutes and checks once a minute. The next run waits in the
  queue and starts when the current one ends, so checks keep going without
  gaps. The Actions tab shows the extra queued runs as cancelled; that is
  expected.
- If College Board's site cannot be read, the run fails and GitHub emails you
  about the failed workflow.

## Changing what is watched

Edit `TEST_DATE`, `COUNTRY` and `CITY` near the top of
`.github/workflows/check-seats.yml`.

## Running it on your own computer

    python check_seats.py

Without the Gmail variables set it prints the alert instead of sending it.
