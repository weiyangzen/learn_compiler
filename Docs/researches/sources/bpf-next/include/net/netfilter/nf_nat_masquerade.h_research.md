# Research: sources/bpf-next/include/net/netfilter/nf_nat_masquerade.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_nat_masquerade.h`
Provides the public entry points for IPv4/IPv6 masquerade and the notifier registration lifecycle used by inet-wide masquerade support. It sits on top of `nf_nat.h`; risks are mostly lifecycle-related, since notifier registration/unregistration must match global masquerade usage.
