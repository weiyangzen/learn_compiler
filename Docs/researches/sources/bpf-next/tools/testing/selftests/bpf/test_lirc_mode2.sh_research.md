# Research: sources/bpf-next/tools/testing/selftests/bpf/test_lirc_mode2.sh

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_lirc_mode2.sh`
- **Purpose:** Root-only wrapper for raw IR/LIRC BPF decoder selftest using `rc-loopback`.
- **Key symbols/config:** Loads `rc-loopback`, discovers matching `/dev/lirc*` and `/dev/input/event*`, runs `test_lirc_mode2_user`, reports colored PASS/FAIL.
- **Dependencies/integration/risk notes:** Requires specific kernel config and device availability; skips if not root or if loopback device is absent.
