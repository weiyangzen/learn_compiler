# Research: sources/bpf-next/net/netfilter/xt_NETMAP.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_NETMAP.c`
- Purpose: `NETMAP` NAT target implementing 1:1 subnet mapping by preserving host bits and replacing network bits.
- Key symbols: `netmap_tg4()`, `netmap_tg6()`, family-specific netmask derivation from min/max address xor, generic `nf_nat_setup_info`.
- Dependencies: conntrack, NAT core, hook-to-manip translation via `HOOK2MANIP`.
- Integration role: `nat` table target usable in prerouting/postrouting/local-in/local-out for DNAT/SNAT style subnet remapping.
- Risks/study notes: correctness depends on min/max defining a contiguous mask; checkentry enforces MAP_IPS and, for IPv4 compat form, exactly one range.
