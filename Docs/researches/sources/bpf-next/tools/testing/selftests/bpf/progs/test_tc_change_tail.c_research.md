# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_change_tail.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_change_tail.c`
- Purpose/integration: TC ingress analogue of the sockmap change-tail test, but with explicit Ethernet/IP/UDP parsing and restore-on-success for trim/grow paths.
- Key symbols/deps/risks: helpers `parse_ip_header()` and `parse_udp_header()`, global `change_tail_ret`, and payload-byte commands `T/G/E/Z`. Direct packet pointers are only valid after `bpf_skb_pull_data(skb, len)`; non-UDP or malformed packets pass through or drop according to test intent.
