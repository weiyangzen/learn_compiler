# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/skb_pkt_end.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/skb_pkt_end.c`
Purpose: packet-end bounds checking and checksum-recompute coverage. `get_iphdr()` enforces a combined Ethernet/IPv4/TCP minimum length, `main_prog()` validates TCP, reads `urg_ptr`, mutates the IP protocol byte through `bpf_skb_store_bytes(..., BPF_F_RECOMPUTE_CSUM)`, and returns the urgent pointer. Risk is this is a classic verifier-bounds test where pointer ordering matters.
