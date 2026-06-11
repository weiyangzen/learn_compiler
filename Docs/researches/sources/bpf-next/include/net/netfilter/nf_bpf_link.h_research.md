# Research: sources/bpf-next/include/net/netfilter/nf_bpf_link.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_bpf_link.h`
Purpose: BPF-to-netfilter link attach interface. Important symbols are `struct bpf_nf_ctx` and config-gated `bpf_nf_link_attach()` with an `-EOPNOTSUPP` stub when unavailable. Dependencies are BPF attrs/progs and nf hook state; integration role is the attach point for netfilter BPF links. Study note: the runtime context exposed to BPF is just `state` plus `skb`.
