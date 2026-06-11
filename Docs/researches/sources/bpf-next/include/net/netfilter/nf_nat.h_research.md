# Research: sources/bpf-next/include/net/netfilter/nf_nat.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_nat.h`
Defines the NAT core interface and per-conntrack NAT extension layout (`nf_conn_nat`), plus hook registration, packet manipulation, checksum adjustment, ICMP reply translation, and initialization status helpers. Important details are `HOOK2MANIP()` hook-to-direction mapping, config-dependent fields like `masq_index`, and `nf_nat_oif_changed()` only being meaningful for masquerade on `POST_ROUTING` original-direction traffic.
