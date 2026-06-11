# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_check_mtu.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_check_mtu.c`
Extensive helper test for `bpf_check_mtu()` in both XDP and TC contexts. It covers default ifindex lookup, explicit ifindex, positive and negative `delta`, input-length mode, oversize detection via `BPF_MTU_CHK_RET_FRAG_NEEDED`, and `BPF_MTU_CHK_SEGS`; the study value is helper contract coverage and distinction between L2 packet length and L3 MTU length.
