# Research: sources/bpf-next/include/net/netfilter/nf_conntrack_bpf.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netfilter/nf_conntrack_bpf.h`
Purpose: registration hooks for exposing conntrack/NAT objects to BPF/BTF when supported. Important symbols are wrapper struct `nf_conn___init` and config-gated `register_*_bpf()` / cleanup stubs. Dependencies are kconfig, conntrack core, debug-info/BTF build settings; integration role is build-time feature plumbing rather than datapath logic. Study note: availability depends on both feature being built and BTF info generation.
