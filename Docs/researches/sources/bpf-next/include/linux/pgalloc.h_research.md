# Research: sources/bpf-next/include/linux/pgalloc.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pgalloc.h`
- Generic helpers for populating upper kernel page-table levels while performing required architecture syncs.
- Important symbols are the macro wrappers `pgd_populate_kernel()` and `p4d_populate_kernel()`.
- Dependencies include `linux/pgtable.h`, `asm/pgalloc.h`, `init_mm`, `ARCH_PAGE_TABLE_SYNC_MASK`, and `arch_sync_kernel_mappings()`.
- Integration role: callers building kernel mappings get compile-time folding over configured page-table levels plus the correct arch sync behavior.
- Risks and study notes: these are deliberately macros, not functions, so compile-time optimization is part of the design. Bypassing them can miss the conditional `arch_sync_kernel_mappings()` step.
