# Research: sources/bpf-next/net/netfilter/nf_nat_ovs.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_nat_ovs.c`
- Purpose: NAT execution helper for Open vSwitch and TC conntrack actions.
- Important symbols: `nf_ct_nat_execute()`, `nf_ct_nat()`.
- Behavior: handles established/related/new ct states, initializes NAT state from action-provided range or null binding, applies reverse NAT for reply direction, and can run both source and destination NAT on a packet.
- Dependencies: NAT core, ICMP/ICMPv6 reply translation, conntrack action flags.
- Integration role: exposes NAT semantics to OVS/TC without going through the ordinary netfilter hook pipeline.
- Risks: hook numbers are synthesized (`LOCAL_IN` for source NAT, `LOCAL_OUT` for destination NAT) to reuse core logic; caller-provided `action` bitmask is both input and output and must be managed carefully.
- Study notes: useful reference for “NAT outside classic hooks” behavior.
