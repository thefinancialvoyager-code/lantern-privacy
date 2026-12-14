# Lantern Privacy Policy

Effective December 13, 2026.

Lantern lets you wake a computer through a second Android device on your local network. The developer does not operate an app data collection server. The app contains no advertisements, analytics, or third-party tracking SDKs.

## Information on your devices

The Receiver stores the computer MAC address, profile name and ID, optional broadcast address and ports, relay configuration, pairing secret and recent verification state. The Sender stores its pairing, synced profile names and IDs, and its selected profile. These settings are encrypted using a key managed by Android Keystore. The Receiver may show local network status and last wake time in its Android notification.

The Sender uses the camera only when you choose to scan the pairing QR code. It processes the camera frames on the phone and does not save or upload them. Android handles biometric or device-credential checks. The app receives the outcome and does not receive biometric templates or your device credential.

## Relay and local network

The app uses the HTTPS relay selected when you pair the devices. By default this is ntfy.sh, operated by a third party. The relay processes topics, connection information such as IP addresses, signed wake and profile-refresh command metadata, and signed acknowledgements. The default relay says it normally caches messages for 12 hours to support reconnects. A self-hosted or other selected relay can have different retention and logging practices. If configured, the relay receives a bearer access token to authorize requests.

The pairing secret, saved MAC address, broadcast address and port settings are kept off the relay. Profile names and IDs included in a profile-list reply are encrypted between the two phones. To wake the computer, the Receiver sends a local Wake-on-LAN packet containing the configured MAC address over your Wi-Fi network. [ntfy privacy policy](https://docs.ntfy.sh/privacy/)

## Retention, control and contact

You can delete or change a target in the Receiver, rotate pairing, or stop the Receiver. To remove the saved settings on both phones, clear Lantern’s app storage or uninstall it on each phone. The selected relay applies its own retention and deletion policy to messages and connection records it has already received.

For support or privacy questions, email thefinancialvoyager@gmail.com. When you contact support, the developer receives your email address and the information you choose to include, and uses them to respond. Keep pairing QR codes, secrets and relay tokens out of support messages.

Lantern is intended for adults configuring their own equipment. It does not require an app account.

