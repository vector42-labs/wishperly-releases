# Wishperly for Mac

Wishperly checks eBay Ireland for items you want. Describe an item, review the search filters and browse three ranked matches at a time. Qwen 3 runs locally and uses feedback from each saved search to improve its rankings.

[Browse downloads and release notes](https://github.com/vector42-labs/wishperly-releases/releases)

## Install on Apple silicon

1. Download **Wishperly-macOS-arm64.dmg** and **SHA256SUMS.txt** from the same release. The automatically generated source archives contain only this repository's public files.
2. In Terminal, open the folder containing both files and run `shasum -a 256 -c SHA256SUMS.txt`. Stop if the check fails.
3. Open the disk image, drag **Wishperly** to **Applications**, eject the disk image and launch Wishperly from Applications. The dashboard opens in your browser on this Mac.
4. To scan eBay, request a device-specific activation code from the person who invited you. Keep your activation code private.

Allow roughly 4 GB of free space. First use downloads Ollama and Qwen 3 (about 2.7 GB). Search descriptions and feedback stay on your Mac during ranking. Scans send your reviewed keywords and optional price limit to eBay.

## Beta builds

Prereleases are public downloads intended for invited testers. They use an ad hoc signature and have no Apple Developer ID or notarization. A matching checksum checks file integrity but does not verify the publisher.

If macOS cannot verify the developer, first confirm the download and checksum with the distributor through a trusted channel. Where your Mac permits it, try opening Wishperly, then choose **System Settings → Privacy & Security → Open Anyway** for this app. Never bypass a malware or damaged-app alert. [Read Apple's safety guidance](https://support.apple.com/en-ie/102445).

For general use, choose a stable release signed with Developer ID and notarized by Apple.
