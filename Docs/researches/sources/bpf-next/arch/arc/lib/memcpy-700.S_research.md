# Research: sources/bpf-next/arch/arc/lib/memcpy-700.S

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/lib/memcpy-700.S`
This ARCompact/ARC700 `memcpy` uses alignment checks, 32-bit word copying when possible, and bytewise fallback otherwise. It preserves the destination pointer in `r5` as return value and handles tail bytes with endian-aware masking/merge of the last loaded word. Integration role is the main `memcpy` on ARCompact builds. Risk: tail handling is subtle and depends on alignment and endianness; overlap is not handled, consistent with `memcpy` contract.
