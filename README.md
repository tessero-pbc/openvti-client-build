# openvti-keyring-build

Builds of the OpenVTI Keyring app under the Tessero identity.

> **Not the store-build home for now.** Store builds run from the store workflow of
> `OpenVTC/openvti-keyring` (`staging.yaml`, identity from its `APP_IDENTITY_JSON` variable). This repo is
> kept for later use; its workflow is a standalone Android build that has not been run.

The app's code lives in [`tessero-pbc/openvti-keyring`](https://github.com/tessero-pbc/openvti-keyring).
Until development moves there, its `feat/agent-connect` branch is a fast-forward-only mirror of the
branch the app ships from. This repo holds only what makes a build of that code OpenVTI Keyring:

- `identity/` — the app identity (application id, bundle id, display name, and later icons), applied
  at build time by the app's `scripts/app-identity/apply-app-identity.mjs`. Nothing is committed to
  the app repo for it.
- `.github/workflows/` — the build workflows.
- The `android-internal` environment — the store, signing and Firebase secrets.

It is a separate repo so that turning on Actions here does not also switch on the app repo's own
workflows.

## Android

Run **Actions → Android build → Run workflow**. Leave `commit` empty to build the current tip of the
mirror branch, or give a full sha that is on it. The run:

1. checks the secrets are all set and the commit is on the mirror branch;
2. checks out the app at that commit and applies `identity/android.json`;
3. builds with over-the-air updates and push notifications off;
4. checks the APK's package name and that the bundle and APK are signed by the upload key;
5. leaves the signed `.aab` (for Google Play) and `.apk` (to side-load) as run artifacts.

It uploads nothing to Google Play. The build number is the run number.

### Secrets (environment `android-internal`)

| Secret | What it is |
| --- | --- |
| `PLAY_UPLOAD_JKS_BASE64` | The upload keystore, base64-encoded |
| `PLAY_UPLOAD_JKS_ALIAS` | The key's alias in it |
| `PLAY_UPLOAD_JKS_PASSWD` | Its password (the store and key password are the same) |
| `GOOGLE_SERVICES_JSON_BASE64` | `google-services.json` from the Firebase project, listing this application id, base64-encoded |
| `MEDIATOR_URL` | The DIDComm mediator invitation URL the app connects to |
| `MAILBOX_MEDIATOR_DID` | Optional. The wallet mailbox mediator's DID; unset, the mailbox is off |

Optional environment variables: `FEEDBACK_EMAIL`, `VTI_MEDIATOR_DID`, `VTI_COMMUNITY_DID`,
`VTI_PERSONA_BASE_URL`.

## iOS

Not yet: it follows once the Apple developer account is ready.
