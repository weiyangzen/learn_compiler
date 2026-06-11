# Research: sources/bpf-next/include/net/netfilter/nf_nat_redirect.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_nat_redirect.h`
Declares IPv4 and IPv6 redirect helpers that apply `nf_nat_range2` redirection at a given hook. This is a narrow API surface; the main integration question is which callers select redirect versus general NAT setup.
