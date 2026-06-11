# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_assign_reuse.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_assign_reuse.c`
End-to-end test for `bpf_sk_assign()` and `sk_reuseport` selection. `tc_main()` parses Ethernet/IP/TCP/UDP packets, snapshots headers for a target `dest_port`, assigns a socket from `sk_map`, and the reuseport programs validate header visibility and record the selected socket cookie; risks are packet-bound checks and protocol-branch coverage.
