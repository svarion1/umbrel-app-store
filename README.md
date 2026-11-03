# Svarion App Store for Umbrel

Community app store for [umbrelOS](https://umbrel.com) by [svarion1](https://github.com/svarion1).

| App | Description | Image |
|---|---|---|
| **CP Job Agent** | Daily search of job postings for "Categorie Protette" (Legge 68/99), AI scoring, application tracker | [`svarion1/cp-job-agent`](https://hub.docker.com/r/svarion1/cp-job-agent) |

![Dashboard](assets/1.jpg)

## Install

1. On your Umbrel open **App Store**, click **⋯** (top right) → **Community App Stores**.
2. Paste `https://github.com/svarion1/umbrel-app-store` and click **Add**.
3. Open **Svarion App Store**, choose **CP Job Agent** → **Install**.
4. Open the app, go to **Impostazioni** and add your free API keys:
   - Tavily: <https://app.tavily.com> (1,000 free credits/month)
   - Gemini: <https://aistudio.google.com/apikey> (Groq optional as fallback)
5. Fill in the profile wizard. The search runs every day at 07:00 (Europe/Rome) and you can start it anytime with **Cerca ora**.

## Access from anywhere with Tailscale

Install the **Tailscale** app on Umbrel and sign in with the same account you use on your phone/laptop, then open:

- `http://umbrel:3868` (MagicDNS), or
- `http://<tailscale-ip-of-umbrel>:3868`

Umbrel asks for your Umbrel password before opening the app. Nothing is exposed to the public internet.

## Data

Everything (profile, jobs, API keys) is stored in SQLite at
`~/umbrel/app-data/svarion-cp-job-agent/data/cp-job-agent.db`, which is kept across updates and included in Umbrel backups.

## Repository layout

```
umbrel-app-store.yml          # store id "svarion"
svarion-cp-job-agent/
  umbrel-app.yml              # app manifest (port 3868)
  docker-compose.yml          # svarion1/cp-job-agent image, /data volume
  data/                       # created on install, owned by user 1000
assets/                       # icon and gallery images
src/                          # git submodule -> private source repo (svarion1/cp-job-agent)
```

`src/` points to a private repository. It is only a reference: Umbrel does not need it, because the app is installed from the public Docker image. Without access to the private repo, `git clone --recurse-submodules` will skip it.
