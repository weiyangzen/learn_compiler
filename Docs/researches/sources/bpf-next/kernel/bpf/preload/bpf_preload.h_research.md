# Research: sources/bpf-next/kernel/bpf/preload/bpf_preload.h

Source group: `group-003904-3196913388e2`
Grouped report: `Docs/researches/groups/group-003904-3196913388e2_research.md`

## `sources/bpf-next/kernel/bpf/preload/bpf_preload.h`
- Shared interface for preload providers.
- Important symbols: `struct bpf_preload_info` carrying link names/handles, `struct bpf_preload_ops`, global `bpf_preload_ops`, and `BPF_PRELOAD_LINKS == 2`.
- Study note: the interface is tiny and assumes exactly two exported links in this module.
