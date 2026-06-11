# Research: sources/bpf-next/arch/xtensa/include/asm/kasan.h

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/include/asm/kasan.h`
Purpose: KASAN virtual layout definitions and init hooks.
Key pieces: `KASAN_START_VADDR`, `KASAN_SHADOW_START/SIZE/OFFSET`, and `kasan_early_init()`/`kasan_init()` stubs.
Integration/risk/study: ties shadow placement to Xtensa page-table region from `kmem_layout.h`.
