# Research: sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/can/test_raw_filter.sh`
- Purpose: environment/setup wrapper for `test_raw_filter`.
- Important symbols/configuration: defaults `CANIF` to `vcan0` and `BITRATE` to `500000`; `setup()` creates `vcan` or configures a physical CAN device, brings it up, and `cleanup()` tears it down.
- Dependencies/integration: sources `../lib.sh`, runs the generated `./test_raw_filter`, and reports through `check_err`/`log_test`/`tests_run`.
- Risks/study notes: strongly depends on `ip link` support for CAN/vcan and on permission to create interfaces; this wrapper is the reason the C test can assume `CANIF` already exists.
