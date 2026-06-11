# Research: sources/bpf-next/tools/testing/selftests/bpf/test_xsk.sh

Source group: `group-004604-fe46319b0964`
Grouped report: `Docs/researches/groups/group-004604-fe46319b0964_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_xsk.sh`
- Purpose: shell runner for AF_XDP selftests, primarily over temporary veth pairs, with optional physical-interface mode.
- Important symbols/config:
  - Sources `xsk_prereqs.sh`, so most helper functions (`validate_root_exec`, `exec_xskxceiver`, `cleanup_exit`, etc.) are external.
  - Generates random interface suffixes from `/dev/urandom`, sets MTU 1500, can enable busy-poll sysfs tuning.
  - Supports `-v`, `-d`, `-i`, `-m`, `-l`, `-t`, `-h`.
  - Runs two phases: normal softirq mode, then busy-poll mode.
- Dependencies:
  - External sourced script `xsk_prereqs.sh`.
  - Tools: `ip`, `/proc/sys`, `/sys/class/net`, and the `${XSKOBJ}` executable.
- Integration role: environment setup and repeated execution wrapper for AF_XDP tests.
- Risks:
  - Heavy dependence on external sourced definitions means this file alone is incomplete operationally.
  - Writes to global sysctls/sysfs knobs and disables IPv6 on created interfaces.
  - Debug/list/help paths short-circuit before cleanup in some flows by design.
- Study notes:
  - The script’s main value is topology/setup automation; actual per-test logic is delegated to `xskxceiver` and the sourced prereq helpers.
