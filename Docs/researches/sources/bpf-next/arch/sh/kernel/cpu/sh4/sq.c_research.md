# Research: sources/bpf-next/arch/sh/kernel/cpu/sh4/sq.c

Source group: `group-000880-7b58c75baf2e`
Grouped report: `Docs/researches/groups/group-000880-7b58c75baf2e_research.md`

## `sources/bpf-next/arch/sh/kernel/cpu/sh4/sq.c`
- Full store-queue management API: remap/unmap physical ranges into SQ virtual space, flush SQ ranges, track allocations, and expose per-CPU sysfs control. Key symbols are `sq_remap()`, `sq_unmap()`, `sq_flush_range()`, `__sq_remap()`, and the `sq_mapping` list/bitmap allocator.
- Integrates with MMU vmalloc/ioremap on MMU builds and direct QACR programming otherwise. Risks include userspace-triggered sysfs remaps, reliance on nonstandard P4SEG behavior, and manual lifetime tracking of mappings.
