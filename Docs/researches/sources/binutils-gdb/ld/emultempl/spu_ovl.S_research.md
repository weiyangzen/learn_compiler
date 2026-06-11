# Research: sources/binutils-gdb/ld/emultempl/spu_ovl.S

Source group: `group-000494-ad2aa700993c`
Grouped report: `Docs/researches/groups/group-000494-ad2aa700993c_research.md`

## `sources/binutils-gdb/ld/emultempl/spu_ovl.S`
Purpose: SPU overlay manager in hand-written assembly, handling overlay return, load, DMA transfer, bookkeeping, and optional IRQ save/restore. Important symbols: `__ovly_return`, `__ovly_load`, `__ovly_load_event`, `_ovly_debug_event`, globals like `__ovly_current`, and many register aliases/constants for DMA (`MFC_*`). Dependencies/integration: tightly coupled to SPU hardware channels, `_ovly_table`, `_ovly_buf_table`, and linker-generated overlay metadata. Risks/study: highly timing-/layout-sensitive code with compile-time conditionals (`OVLY_IRQ_SAVE`, `OVL_STUB_SIZE`); understanding register conventions and DMA synchronization is essential.
