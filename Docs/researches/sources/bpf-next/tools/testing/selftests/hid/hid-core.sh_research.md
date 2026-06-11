# Research: sources/bpf-next/tools/testing/selftests/hid/hid-core.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/hid-core.sh`
- Purpose: wrapper selecting `test_hid_core.py`.
- Important symbols/config: exports `TARGET` then runs the common test runner.
- Integration/risk/study: behavior, dependencies, and skips come entirely from `run-hid-tools-tests.sh` and the Python suite.
