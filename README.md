# Titan Editing OS (TEOS)

Titan Editing OS turns raw talking-head clips into finished short-form reels, edited in your own style. You hand it a folder of
clips, it learns the way you like your reels cut, makes the cut, designs the motion graphics and sound, and renders the video.
It runs on your own computer, inside Claude.

This repository is the installer. It holds no editing code. It adds one small plugin to Claude that downloads and sets up
the real app after you enter the licence key from your purchase email.

## What you need

- A Titan Editing OS licence key (it looks like `TEOS-XXXX-XXXX-XXXX-XXXX`)
- The Claude desktop app, signed in, with the **Code** tab
- Windows 10 or 11, or a Mac with Apple Silicon (M1 or newer, macOS 14 or newer)
- About 6 GB of free disk space for the install, plus roughly 1 GB per minute of video while you edit
- An internet connection for the first install (the download is about 3 GB and can take up to an hour on a slow line)

You do not need to open a terminal, install Python, or install anything else yourself.

## Install, step by step

1. Open the Claude desktop app and go to the **Code** tab.
2. Start a new session and paste this whole message:

   > Add the plugin marketplace from this URL and install the plugin from it:
   > `https://raw.githubusercontent.com/tayyabali123/titan-editing-os-setup/main/.claude-plugin/marketplace.json`
   > The marketplace is called `titan-editing-os`. Then enable the plugin `titan-editing-os-setup@titan-editing-os`.

3. When Claude says the plugin is enabled, **start a new session**. Claude only loads new plugins when a session starts.
4. In the new session, type `/titan-editing-os-setup:setup` and press Enter.
5. Claude asks for your licence key. Paste it in. It will say which key it received by its last four characters only.
6. Let it run. Keep Claude open and your computer plugged in. If it stops for any reason, run the same command again: it picks up
   where it left off.
7. When it reports that everything is ready, **start another new session**. The full editing skills are installed at this point
   and load only in a new session.

## Using it

- `/titan-editing-os:playbook` sets up your editing style: pick a ready-made one, or have Claude study reels you love and write
  your own.
- `/titan-editing-os:reel` edits a reel. Give it the folder with your clips.

## Your licence

- One key works on **2 computers**.
- The app checks the key online about once a day and keeps working offline for 7 days.
- Only the key, an anonymous computer id, the computer's name and the app version are sent.
- New laptop? In your old session run `/titan-editing-os-setup:setup move` to free that computer's slot, then install on the new
  one with the same key.
- Updates: run `/titan-editing-os-setup:setup update`.

## Lost your key?

Open <LICENCE_URL>/find-key and enter your payment id (it starts with `pay_` and is in your receipt email) and the email you
paid with. Or search your inbox for "Titan Editing Operating System".

## Help

Write to support@preptitans.org and include the last lines of `install.log` from your `TitanEditingOS` folder if the install
stopped.

---

All rights reserved. This repository is published so the installer can be fetched; it is not licensed for reuse or
redistribution.
