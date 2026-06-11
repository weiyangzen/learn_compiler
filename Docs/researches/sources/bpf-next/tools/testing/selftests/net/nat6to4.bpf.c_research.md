# Research: sources/bpf-next/tools/testing/selftests/net/nat6to4.bpf.c

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nat6to4.bpf.c`
Purpose: two TC BPF programs that translate ingress IPv6 Ethernet frames to IPv4 (`sched_cls_ingress6_nat_6_prog`) and egress IPv4 to IPv6 (`sched_cls_egress4_snat4_prog`). Important symbols are the `SEC()` sections, explicit header validation, fixed translated addresses (`192.168.1.2/192.168.1.1` and `2001:db8::1/::2`), manual checksum math, and `bpf_skb_change_proto()` plus `bpf_csum_update()` for skb mutation. Dependencies: clsact/TC attach points, verifier-safe bounds checks, `bpf_helpers`/`bpf_endian`, and checksum-neutral address assumptions. Risks/study notes: hardcoded address mapping, only a narrow protocol set is supported, IPv4 options/fragments are rejected, and correctness depends on checksum-neutral design rather than L4 checksum recomputation.
