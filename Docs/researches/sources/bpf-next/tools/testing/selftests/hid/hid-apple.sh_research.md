# Research: sources/bpf-next/tools/testing/selftests/hid/hid-apple.sh

Source group: `group-004617-5803f7c41d8a`
Grouped report: `Docs/researches/groups/group-004617-5803f7c41d8a_research.md`

## `sources/bpf-next/tools/testing/selftests/hid/hid-apple.sh`
- Purpose: narrow wrapper selecting `test_apple_keyboard.py` and delegating execution to `run-hid-tools-tests.sh`.
- Important symbols/config: only `TARGET=test_apple_keyboard.py`.
- Integration/risk/study: all real logic is centralized in the shared runner and Python tests; this file exists to expose one kselftest entrypoint per HID scenario.
