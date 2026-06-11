# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ip_check_defrag.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/ip_check_defrag.c`
Purpose: end-to-end validation that netfilter defragmentation happens before a BPF netfilter program with `BPF_F_NETFILTER_IP_DEFRAG` sees packets. Important symbols are the two-netns topology constants, `setup_topology()`, `attach()`, `send_frags()/send_frags6()`, and `skel->bss->shootdowns`. Dependencies: network namespaces, veth setup through shell helpers, raw sockets, prebuilt fragment blobs from `ip_check_defrag_frags.h`, and `ip_check_defrag.skel.h`. Risks/study notes: very environment-sensitive; the success criterion is indirect (server receives full message and echoes it back while BPF records zero fragment shootdowns).
