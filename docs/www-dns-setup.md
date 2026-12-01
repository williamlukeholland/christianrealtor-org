# Making www.christianrealtor.org work

**Status (checked November 17, 2026):** `www.christianrealtor.org` has no DNS
record, so anyone who types "www", or follows an old link that uses it, gets a
"site can't be reached" error. The main address, `christianrealtor.org`, works
correctly.

This folder (`docs/`) is outside `ChristianRealtor.org/`, so this file is not
published to the website.

## What we found

| Check | Result |
|---|---|
| Nameservers (who controls DNS) | `ns12.wixdns.net`, `ns13.wixdns.net`, so DNS is managed in **Wix** |
| `christianrealtor.org` A record | `75.2.60.5` (Netlify's load balancer), correct, leave it alone |
| `www.christianrealtor.org` | No record at all, which is the problem |
| `http://` to `https://` | Already redirects correctly |

## The fix: two settings, about 10 minutes

### Step 1: Find your Netlify site address
1. Log in to Netlify and open the christianrealtor.org site.
2. Go to **Domain management** (in older layouts: Site configuration → Domain management).
3. Note the default address that ends in **`.netlify.app`** (for example
   `something-something-123.netlify.app`). You'll need it in Step 3.

### Step 2: Tell Netlify about the www address
1. On the same **Domain management** page, look under **Production domains**.
2. If `www.christianrealtor.org` is not listed, choose **Add a domain** (or
   **Add domain alias**) and enter `www.christianrealtor.org`.
3. Make sure **`christianrealtor.org`** (without www) is marked as the
   **Primary domain**. If it isn't, use the options menu next to it and choose
   **Set as primary domain**.

Why: Netlify automatically sends visitors from any domain alias to the primary
domain with a permanent (301) redirect. That keeps one address for search
engines, which matches the canonical tags on every page.

### Step 3: Add the DNS record in Wix
1. In Wix, go to **Domains**, open christianrealtor.org, and choose
   **Manage DNS records** (sometimes under the "…" menu → Manage DNS Records).
2. In the **CNAME** section, add a record:

   | Field | Value |
   |---|---|
   | Host name | `www` |
   | Value / Points to | your Netlify address from Step 1, e.g. `something-something-123.netlify.app` |
   | TTL | leave the default (1 hour is fine) |

3. Save. Do **not** change the existing A record for the main domain
   (`75.2.60.5`), the MX (email) records, or the Google verification records.

If Wix already shows a `www` CNAME pointing somewhere else (for example to a Wix
address), edit that record instead of adding a second one.

### Step 4: Wait, then confirm HTTPS
- DNS changes usually take effect within an hour but can take up to 48 hours.
- Back in Netlify **Domain management → HTTPS**, Netlify should issue a
  certificate that covers both addresses. If it says the certificate is
  pending or failed, choose **Verify DNS configuration** and then
  **Renew certificate** once DNS has updated.

## How to check it worked

Each of these should end at `https://christianrealtor.org/` after a single
permanent redirect:

- `http://www.christianrealtor.org/`
- `https://www.christianrealtor.org/`
- `https://www.christianrealtor.org/difference` should end at `https://christianrealtor.org/difference`

Claude can run these checks for you once the DNS change is in place.

## Nothing to change in the website code

No repository change is needed. The canonical tags, sitemap, and `netlify.toml`
redirects already use `https://christianrealtor.org` without www.
