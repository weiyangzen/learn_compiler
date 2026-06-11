# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/radix.h`
Purpose: Radix MMU backend definitions and helpers for 64-bit Book3S.

Important symbols/configuration: Radix table val/bad bits, geometry, virtual layout macros, `radix__pte_update`, `radix__set_pte_at`, `radix__pmd_bad/pud_bad`, THP helpers, vmemmap creation/removal, kernel page mapping, radix tree size encoding.

Dependencies: Includes radix geometry headers, `cmpxchg.h`, TLB flush radix header, CPU feature detection.

Integration role: Provides the mode-specific implementation that `pgtable.h` dispatches to when radix is enabled.

Risks: Comments explicitly choose to avoid `ptesync` in `set_pte_at` for performance, tolerating spurious faults; that is subtle and architecture-dependent. Hugepage and vmemmap hooks are central to correctness.

Study notes: This is the radix counterpart to the hash headers; the update path is much simpler because there is no external hash table.
