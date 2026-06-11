# Research: sources/bpf-next/include/net/netfilter/ipv4/nf_dup_ipv4.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/ipv4/nf_dup_ipv4.h`
Purpose: IPv4 packet duplication helper declaration for netfilter actions. Key symbol is `nf_dup_ipv4()`, parameterized by netns, skb, hook, gateway, and output ifindex. Integration role is underlying helper for dup/fwd style actions in IPv4 hooks. Study note: duplication semantics are not visible here.
