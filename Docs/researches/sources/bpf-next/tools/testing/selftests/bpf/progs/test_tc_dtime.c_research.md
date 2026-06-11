# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_dtime.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_tc_dtime.c`
- Purpose/integration: comprehensive TC delivery-time timestamp propagation test across end-host and forwarding namespaces for TCP/UDP, IPv4/IPv6, and redirect-versus-routing modes.
- Key symbols/deps/risks: large state arrays `dtimes`/`errs`, selector `test`, interface globals `IFINDEX_SRC/DST`, parsing helper `skb_get_type()`, and stage programs `egress_host`, `ingress_host`, `ingress_fwdns_prio100/101`, `egress_fwdns_prio100/101`. Heavy reliance on `skb->tstamp`, `skb->tstamp_type`, and `bpf_skb_set_tstamp()`; comments document expected visibility differences between ingress and egress.
