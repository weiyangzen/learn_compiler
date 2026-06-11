# Research: sources/elfutils/tests/run-debuglink.sh

Source group: `group-004726-e82729501ab1`
Grouped report: `Docs/researches/groups/group-004726-e82729501ab1_research.md`

## `sources/elfutils/tests/run-debuglink.sh`
- Purpose/integration: simple golden-output test for the `debuglink` utility over three prerecorded inputs, two with `.gnu_debuglink` and one without. It uses `testrun_compare` from unavailable `test-subr.sh` and checks both linked filename and CRC rendering.
- Risks/study notes: only stdout format is covered; no negative CRC/path mismatch cases are exercised. This is a compact CLI contract test.
