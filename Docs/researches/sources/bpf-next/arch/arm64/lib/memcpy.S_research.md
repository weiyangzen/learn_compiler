# Research: sources/bpf-next/arch/arm64/lib/memcpy.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/memcpy.S`
Combined `memcpy`/`memmove` backend with overlap-safe forward/backward large-copy paths, small/medium size specializations, and optional MOPS replacement. Important symbols are `__pi_memcpy_generic`, `__pi_memcpy`, and aliases for `memcpy`/`memmove`; integration is foundational across the architecture. Study notes: the overlap check only exists for large copies, and the aliasing of memmove to memcpy is safe because the generic routine explicitly handles overlap.
