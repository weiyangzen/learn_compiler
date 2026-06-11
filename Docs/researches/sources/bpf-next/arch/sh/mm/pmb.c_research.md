# Research: sources/bpf-next/arch/sh/mm/pmb.c

Source group: `group-000883-6d54a3331d84`
Grouped report: `Docs/researches/groups/group-000883-6d54a3331d84_research.md`

## `sources/bpf-next/arch/sh/mm/pmb.c`
- Purpose: full PMB management layer for large privileged mappings, PMB-backed ioremap, synchronization with bootloader state, coalescing, debugfs, and resume restore.
- Important symbols: `struct pmb_entry`, size table `pmb_sizes[]`, mapping helpers `pmb_bolt_mapping()`, `pmb_remap_caller()`, `pmb_unmap()`, init pipeline `pmb_synchronize()/pmb_coalesce()/pmb_init()`, and debug/syscore support.
- Dependencies/integration: tied to cache policy conversion, uncached execution for PMB register writes, mem layout (`memory_start/end`), vmalloc space allocation, and early param `pmb=iomap`.
- Risks/study notes: compound mappings are linked then optionally merged into larger PMB sizes; validity is limited to kernel-space, non-user mappings; bootloader-established PMB entries are rewritten/sanitized, so init ordering matters.
