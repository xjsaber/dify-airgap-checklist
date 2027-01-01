# Dify Air-Gap Deployment Checklist

Can your team reinstall the same build with outbound access blocked? Run this check in a disposable environment before a site visit.

**Connected build host → Approved transfer → Isolated test host**


## 01   Define the target

- [ ] Record the Dify and plugin daemon versions, OS, CPU architecture, Docker Compose version and required model plugins.
- [ ] List approved internal endpoints for DNS, certificates, storage and model inference. Keep credentials on the target side.

## 02   Prepare the bundle online

- [ ] Pin image digests and plugin versions. Include compatible runtime dependencies and a clean configuration template.
- [ ] Check redistribution rights. Record source, version and SHA-256 for each file. Keep a trusted copy of the manifest separately.

## 03   Verify the transfer

- [ ] Use the site’s approved transfer process. Verify hashes and signatures before loading. Stop on missing files or mismatches.

## 04   Test without internet access

- [ ] Start with empty caches. Load images locally, install the plugin and run a test prompt against the internal model.
- [ ] Restart and repeat. Review network logs for attempted external calls. Record failed dependencies without exporting secrets.

## 05   Rehearse recovery

- [ ] Restore a test backup with its matching configuration and prior images. Repeat the same prompt and record the result.

PASS   Clean install, restart and restore succeed without external calls. Otherwise record the blocker, version and owner before retrying.

Independent planning aid. No deployment or compatibility certification.

## Help shape the offline kit

Which dependency broke your last installation? [See the proposed kit and join the waitlist](https://xjsaber.github.io/dify-airgap-checklist/) or [open the private response form](https://docs.google.com/forms/d/e/1FAIpQLSe4BtnMaw8J21JZrLE_OlYuFfMJQvvpub9fpAxScajA5v8F-Q/viewform?hl=en). No payment. Never post customer data, credentials or logs.

Independent project, unaffiliated with Dify. Star this repository to bookmark the guide.
