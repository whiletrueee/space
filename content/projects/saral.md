---
title: Saral
logline: A home screen for my grandparents' Android phones. One screen, Hindi first, no ads, and the Panchang of Kashi on top. It is on their phones every day.
status: live
url: https://whiletrueee.com/projects/saral/try/
date: 2026-11-15T15:00:00+05:30
stack: Java · Android SDK, no Gradle · adb · Swiss Ephemeris · Python
stats: 2 phones | 44 apps removed | 730 days of Panchang | 146 KB app
---

## The problem

I gave my grandparents two new phones, the Motorola moto g37 power. In the first week, the phones did these things:

- Ads came on the lock screen, and apps that nobody asked for installed themselves.
- Notifications came all day. Most of them were from apps that they did not use.
- One wrong swipe opened a different screen, and they did not know how to go back.
- The text was English. The icons were small and changed after each update.

They want to do four things: call family, make a WhatsApp video call, look at photos, and know the tithi of the day. A normal Android phone made all four things difficult.

I live far away. A fix had to work without me next to the phone.

## What it is

Saral (सरल, "simple") is an Android launcher. It replaces the home screen. Everything is on one screen, with large tiles. Each label is in Hindi first, with English below.

![The home screen: the time, the date in Hindi and English, today's Panchang, and large tiles.](/projects/saral/home.jpg)
![The lock screen: a large clock and one instruction, "swipe up".](/projects/saral/lock.jpg)

- **Contacts.** Each person has a large photo, a Call button and a WhatsApp video button.
- **Calls.** Recent calls, with the missed calls marked. The Calls tile shows a count of new missed calls.
- **Panchang.** The tithi, the paksha and the month of the day, and the next festival. Tap it to see the full day (nakshatra, yoga, sunrise, sunset) or the month.
- **Battery.** When the battery is below 20%, a large message tells them to charge the phone.
- **No way to get lost.** There are only a few screens, and Back goes one step back. The Home button always comes back to Saral. There are no hidden gestures.

[Try the clickable mockup](/projects/saral/try/) in your browser. It uses sample contacts.

Saral is open source (MIT). The launcher, the setup script and the Panchang generator are on [GitHub](https://github.com/whiletrueee/saral).

## Decisions

### A launcher, not a "senior mode"

Senior modes and simple-launcher apps exist. I tried them. They had ads, English-only labels, or a subscription. Some of them sent data to a server. A launcher is the one app that is always on screen, so I made my own.

### Remove first, then add

Before I wrote the launcher, I removed the noise. A setup script connects to the phone over Wi-Fi with adb. It removes 44 pre-installed apps (ad lock screens, app installers, games), mutes the protected ones, and turns on ad blocking for the whole phone with a private DNS. The script also saves the original state of the phone and writes a restore script, so each change can be undone.

The second phone took one command: `./setup.sh`.

### The family has the controls, not the user

Settings that can break the phone are in a hidden family menu. To open it, you tap the clock seven times and type a PIN. From this menu, the family can change the apps on the home screen, turn ad blocking on or off, or go back to the normal Android launcher. My grandparents do not see it.

### The Panchang is calculated, not downloaded

The Panchang is important to them, and every app for it is full of ads. So the phone carries the data. A Python script calculates each day for Varanasi with the Swiss Ephemeris: tithi, nakshatra, yoga, sunrise and the festivals. It uses the Purnimanta months of North India. A second script compares the festival dates with a printed calendar. The data for two years is 24 small files, and they go in the app. The phone needs no internet for it.

## What broke

- **The WhatsApp video button stopped working.** WhatsApp 2.26.45 ignored the Android intent that starts a call to a contact. There was no error. For some weeks, the button opened the chat with that person, and they tapped the video icon. WhatsApp 2.26.47 accepts the intent again, so the button starts the video call with one tap.
- **The lock screen said "press and hold to edit".** A long press on the lock screen opened a wallpaper editor. I turned off the two system apps that caused it. Now Saral draws its own lock screen wallpaper with one instruction in Hindi.
- **Wireless debugging was not reliable from my Mac.** The phone did not show up by name on the network. The fix is a small scan for the open port.

## For engineers

- **No build system.** Plain Java and framework Views. A shell script calls `aapt2`, `javac`, `d8`, `zipalign` and `apksigner` directly. The full build takes a few seconds. The APK is 146 KB, with two years of Panchang data inside.
- **No libraries.** No AndroidX and no Compose. Approximately 2,200 lines of Java. Min SDK 28, target SDK 36.
- **Install with adb, not a store.** The app needs the call log permission. Android blocks that permission for sideloaded APKs from a browser, but not for `adb install`. The build script also sets the HOME role.
- **Config as a file.** A `config.json` in the app's external files folder holds the tiles, text size and PIN. The family can change it from a computer without a new build.
- **Ad blocking in a Quick Settings tile.** The tile writes the private DNS settings (granted `WRITE_SECURE_SETTINGS` over adb) and points them at AdGuard DNS.
- **Updates.** One release keystore, a version bump in the manifest, and `./build.sh install` over Wi-Fi. A crash log goes to a file that I can pull with adb.
