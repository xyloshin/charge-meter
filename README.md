<img src="assets/charge-meter.png" alt="" width="88" height="88">

# Charge Meter

See how many watts are going into your MacBook battery. Charge Meter shows a small dial and the current reading in the menu bar while your battery charges. Click the reading to see the estimated time to full.

**Download `Charge-Meter-macOS.zip` from the latest release in the Releases section.** One download works on Apple silicon and Intel Macs running macOS 14 or later.

## Install

1. If you already use Charge Meter, quit the running copy first.
2. Open the ZIP and drag **Charge Meter** into Applications.
3. Launch Charge Meter from Applications and plug in your MacBook.

The dial appears only during active charging. It hides when the battery is full, when you unplug, or when macOS pauses charging. Charge Meter keeps running in the background and reappears when charging resumes.

To quit, click the dial and choose **Quit Charge Meter**. If the dial is hidden, open Activity Monitor, search for `ChargeMeter` and quit the process.

## Understand the reading

Charge Meter samples battery current and voltage about every ten seconds. Your Mac also uses power to run, so the reading can be lower than the wattage printed on the charger. The reading can change as the battery fills or your workload changes.

If macOS has no power reading yet, the menu bar says **Charging**. The menu shows **Estimating time to full…** until macOS supplies an estimate.

## Privacy and updates

Battery readings stay on your Mac. Charge Meter has no account, analytics, stored history or automatic updater. To update, quit the app and replace it with the new download.

To verify a download, save `SHA256SUMS.txt` beside the ZIP and run this command in that folder.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

For help, include your Mac model, macOS version and what happened in a GitHub issue. Leave out serial numbers and other private information.
