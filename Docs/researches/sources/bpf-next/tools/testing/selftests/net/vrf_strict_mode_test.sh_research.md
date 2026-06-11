# Research: sources/bpf-next/tools/testing/selftests/net/vrf_strict_mode_test.sh

Source group: `group-004657-68843fe0cda8`
Grouped report: `Docs/researches/groups/group-004657-68843fe0cda8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/vrf_strict_mode_test.sh`
- Purpose: exercises the per-netns `net.vrf.strict_mode` sysctl and table-ID uniqueness rules for VRF devices.
- Important symbols/config: `read_strict_mode`, `enable/disable_strict_mode*`, `add_vrf*_check`, `vrf_strict_mode_tests_init/testns/mix`.
- Dependencies/integration: `lib.sh`, `ip`, `modprobe vrf`, `/proc/sys/net/vrf/strict_mode`.
- Risks/study notes: expected return codes are specific (`0`, `1`, `2`) and assume current `ip` behavior; “init” is a logical alias handled by helper logic, not a literal namespace.
