# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-radix.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/tlbflush-radix.h`
Purpose: Radix MMU TLB/PWC flush API and page-size translation helpers.

Important symbols/configuration: `RIC_FLUSH_*`, `psize_to_rpti_pgsize`, `mmu_get_ap`, global/local radix flush prototypes, hugetlb and collapsed-PMD flush hooks.

Dependencies: Hypervisor call encodings (`hvcall.h`), `mmu_psize_defs`, optional `CONFIG_PPC_RADIX_MMU`.

Integration role: Central interface for radix-specific TLB invalidation at page, range, mm, LPID, and all-system scopes.

Risks: Unsupported builds provide `WARN_ON(1)` stubs, so accidental calls outside radix configs are obvious but fatal in practice. Page-size encoding mismatches would break invalidation precision.

Study notes: This file is mostly declarations plus small encoding helpers; implementation is elsewhere.
