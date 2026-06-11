# Research: sources/bpf-next/arch/s390/include/asm/barrier.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/barrier.h`
Purpose/role: defines s390 memory-barrier semantics and release/acquire helpers. `bcr_serialize()`, `__mb()`, `__smp_*` mappings, and `array_index_mask_nospec()` are the important parts.

Dependencies/integration: generic barrier code builds on these definitions. Study notes: full ordering uses a serializing `bcr`, but read/write barriers are compiler barriers only here; the speculation helper uses compare/subtract instructions and has a constant-size fast path.
