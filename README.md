# OXDEV-75189 / OXDEV-75188 verification repo

Purpose-built to verify the oxwrapper fix for OXDEV-75189/OXDEV-75188 in the dev environment
after deploy. Contains the *exact* fixture files from `trivy-mirror` that triggered both
tickets, at their real paths, plus one real (non-testdata) vulnerable dependency for contrast.

## What to expect after scanning with the fixed oxwrapper

| File | CVE | Path type | Expected severity |
|---|---|---|---|
| `pkg/fanal/analyzer/language/c/conan/testdata/happy/conan.lock` | zlib@1.2.12 (OXDEV-75189) | `testdata/` | **Info** (was Critical) — should carry a "Testing Code" severity factor |
| `pkg/dependency/parser/java/jar/testdata/testimage/gradle/build.gradle` | log4j@1.2.17 (OXDEV-75188) | `testdata/` | **Info** (was Critical) — should carry a "Testing Code" severity factor |
| `requirements.txt` | requests==2.5.3 (session fixation, CVE-2014-1829/CVE-2018-18074 family) | real/production path | Unchanged — should stay at its normal severity, **not** downgraded |

The third row is the regression check: it proves the fix only affects testdata/docs/dev-env
paths and doesn't accidentally suppress real findings.

## How to use

1. Push this repo to whatever VCS/org is wired to the dev environment.
2. Onboard/scan it in the OX App against the `development`-branch oxwrapper build.
3. Open each of the three issues and confirm the severity/factor matches the table above.
