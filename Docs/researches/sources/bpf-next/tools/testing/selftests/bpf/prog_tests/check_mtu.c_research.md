# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/check_mtu.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/check_mtu.c`
- Purpose: validates `bpf_check_mtu`-style behavior for XDP and TC programs, both attached and `bpf_prog_test_run_opts()`-driven. `test_check_mtu_xdp_attach()` inspects `bpf_link_info`; `test_check_mtu_xdp()` and `test_check_mtu_tc()` preload rodata constants and verify BSS MTU capture.
- Dependencies/integration: uses `test_check_mtu.skel.h`, packet fixtures from `network_helpers.h`, and direct sysfs read of `/sys/class/net/lo/mtu`. Risks/study notes: mutates loopback MTU temporarily in `test_chk_segs_flag()`, assumes ifindex `1` for `lo`, and depends on helper/kernel support for XDP/TC test execution.
