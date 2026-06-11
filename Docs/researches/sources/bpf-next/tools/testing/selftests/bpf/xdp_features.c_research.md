# Research: sources/bpf-next/tools/testing/selftests/bpf/xdp_features.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/xdp_features.c`
Purpose: user-space control app for validating that a NIC’s advertised XDP feature flags match observed runtime behavior, split between DUT and tester roles. Important symbols are the `env` struct, TLV command exchange using `xdp_features.h`, libbpf skeleton use (`xdp_features.skel.h`), control/data sockets, XDP program selection/attach logic, and feature mapping in `get_xdp_feature()`. Integration role: orchestrates real network experiments around companion BPF programs/maps and prints advertised-vs-detected results. Risks/study notes: networking/threading/resource management is manual; `dut_run_echo_thread()` appears to assign to `sockfd` incorrectly in the visible code, so review pointer/value handling carefully.
