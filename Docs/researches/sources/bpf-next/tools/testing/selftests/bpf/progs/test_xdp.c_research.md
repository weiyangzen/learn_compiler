# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp.c`
- Purpose/integration: classic XDP IP-in-IP / IPv6-in-IPv6 encapsulation sample used as a selftest target.
- Key symbols/deps/risks: `rxcnt`, `vip2tnl`, helpers `count_tx`, `get_dport`, `set_ethhdr`, `handle_ipv4`, `handle_ipv6`, and `_xdp_tx_iptunnel`. Uses `bpf_xdp_adjust_head()` to prepend an outer IP header and transmit with `XDP_TX`; success depends on user space populating `vip2tnl`.
