# Research: sources/bpf-next/arch/xtensa/boot/boot-redboot/bootstrap.S

Source group: `group-000956-46e633430997`
Grouped report: `Docs/researches/groups/group-000956-46e633430997_research.md`

## `sources/bpf-next/arch/xtensa/boot/boot-redboot/bootstrap.S`
Purpose: RedBoot loader stub that relocates itself, clears BSS, decompresses/copies the kernel, flushes caches, and jumps to kernel start.
Key pieces: `_start`/`_reloc`, cache maintenance macros, stack/heap reservations, optional `gunzip` path, and fallback raw copy path.
Integration/risk/study: highly layout-sensitive; comments describe load/parameter overlap constraints, and decompression scratch sizing (`STACK_SIZE`, `HEAP_SIZE`) is a practical risk area.
