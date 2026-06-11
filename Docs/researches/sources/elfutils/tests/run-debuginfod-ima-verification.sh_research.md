# Research: sources/elfutils/tests/run-debuginfod-ima-verification.sh

Source group: `group-004725-c574d30141c7`
Grouped report: `Docs/researches/groups/group-004725-c574d30141c7_research.md`

## `sources/elfutils/tests/run-debuginfod-ima-verification.sh`
Purpose: validates IMA signature verification on RPM-delivered artifacts, including both a normal RPM path and a `--koji-sigcache` path. Important configuration: `DEBUGINFOD_URLS="ima:$IMA_POLICY http://127.0.0.1:$PORT..."`, `DEBUGINFOD_IMA_CERT_PATH`, optional in-test resigning via `rpmsign`/`gpg`/`openssl`, corruption with `dd`, missing-file-signature handling, and metrics check for `ima-sigs-extracted`. Integration role is security enforcement for signed archive content. Risks: heavy external dependencies, many host-version conditions, and the signing branch is disabled with `false`, so most environments use presigned fixtures only.
