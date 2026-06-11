# Research: sources/bpf-next/mm/pgalloc-track.h

Source group: `group-004015-8134a4f3a0f8`
Grouped report: `Docs/researches/groups/group-004015-8134a4f3a0f8_research.md`

## `sources/bpf-next/mm/pgalloc-track.h`
- Purpose: thin tracked wrappers around page-table allocation helpers that report which upper page-table levels were newly allocated.
- Important symbols/config: `p4d_alloc_track()`, `pud_alloc_track()`, `pmd_alloc_track()`, and `pte_alloc_kernel_track()`. They OR bits like `PGTBL_PGD_MODIFIED`, `PGTBL_P4D_MODIFIED`, `PGTBL_PUD_MODIFIED`, `PGTBL_PMD_MODIFIED` into `pgtbl_mod_mask`.
- Dependencies: only active under `CONFIG_MMU` for upper levels; relies on low-level allocators like `__p4d_alloc()`, `__pud_alloc()`, `__pmd_alloc()`, `__pte_alloc_kernel()` and offset helpers.
- Integration role: lets callers perform page-table creation while preserving a compact “which levels changed” summary, useful for later synchronization or architecture-specific follow-up.
- Risks/study notes: the macro `pte_alloc_kernel_track()` embeds side effects in a ternary expression, so call sites need to treat it as an expression, not a simple function. This file is small but semantically important for callers that must know whether a walk mutated the page-table tree.
