# Research: sources/bpf-next/tools/testing/selftests/net/openvswitch/openvswitch.sh

Source group: `group-004651-6e2e05316312`
Grouped report: `Docs/researches/groups/group-004651-6e2e05316312_research.md`

## `sources/bpf-next/tools/testing/selftests/net/openvswitch/openvswitch.sh`
Purpose: top-level kselftest driver for Open vSwitch kernel datapath coverage; it defines the manifest in `tests`, provisions per-test sandboxes, and runs datapath, vport, flow, upcall, tunnel, psample, NAT/CT, and drop-reason scenarios. Important symbols are the sandbox helpers (`sbx_add`, `ovs_setenv`, `ovs_sbx`, `on_exit`), flow/datapath wrappers around `ovs-dpctl.py`, and `run_test`, which enforces module/pyroute2 availability and kselftest result codes. Dependencies are `python3`, `ovs-dpctl.py`, `ip`, `ping`, `arping`, `nc`, `tcpdump`, `perf`, `pahole`, and kernel `openvswitch`; integration is via shell orchestration plus log files under `ovs_dir`. Risks/study notes: cleanup is shell-script text prepended into `cleanup` and sourced on exit, so failures can cascade; some checks rely on `dmesg`, `perf script`, grep timing, and `eval test_${tname}`, which are effective but brittle and timing-sensitive.
