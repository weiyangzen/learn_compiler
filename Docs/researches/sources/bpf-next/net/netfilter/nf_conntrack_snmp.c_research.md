# Research: sources/bpf-next/net/netfilter/nf_conntrack_snmp.c

Source group: `group-004109-ed23b538b780`
Grouped report: `Docs/researches/groups/group-004109-ed23b538b780_research.md`

## `sources/bpf-next/net/netfilter/nf_conntrack_snmp.c`
- Purpose: SNMP broadcast helper that keeps track of broadcast/reply behavior and lets NAT rewrite if needed.
- Important symbols/config: module param `timeout`, exported `nf_nat_snmp_hook`, `snmp_conntrack_help()`, single expectation policy `exp_policy`, helper definition for IPv4/UDP port 161.
- Dependencies/integration: built around `nf_conntrack_broadcast_help()` plus an optional NAT callback. Registered as helper `"snmp"`.
- Risks/study notes: scope is narrow: IPv4-only, UDP/161-only, single expected flow. Most interesting behavior is delegated to broadcast helper and NAT hook, not implemented here.
