# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_peer.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_peer.c`
- Purpose/integration: TC peer-redirect selftest covering L2 peer redirect, L3 redirect, and manual Ethernet header construction before peer redirect.
- Key symbols/deps/risks: `IFINDEX_SRC/DST`, fixed `src_mac`/`dst_mac`, and programs `tc_dst`, `tc_src`, `tc_dst_l3`, `tc_src_l3`. `tc_src_l3` prepends an Ethernet header with `bpf_skb_change_head()` and several `bpf_skb_store_bytes()` calls; any failure drops.
