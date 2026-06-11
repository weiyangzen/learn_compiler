# Research: sources/bpf-next/arch/arm64/kernel/pi/map_range.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/map_range.c`
Purpose: generic PI-stage page-table population helpers for contiguous virtual-to-physical mappings and initial idmap creation. Important symbols are recursive `map_range()` and `create_init_idmap()`. Dependencies include arm64 page-table constants, descriptor encodings, and linker section markers used for `_stext`..`_end` idmap coverage. Integration role: this is the low-level allocator-free mapper used by early boot to build both idmap and kernel mappings. Risks are descriptor-level correctness around contiguous mappings (`PTE_CONT`), alignment-dependent recursion, and implicit reliance on MMU-off physical pointer arithmetic. Study notes: `level`, `may_use_cont`, and `va_offset` are the three parameters that explain most call-site behavior.
