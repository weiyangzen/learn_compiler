# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-4k.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-4k.h`
Purpose: Hash-MMU page-table geometry and helpers for 64-bit systems using 4K base pages.

Important symbols/configuration: `H_*_INDEX_SIZE`, `MAX_EA_BITS_PER_CONTEXT`, `H_KERN_MAP_SIZE`, `H_KERN_VIRT_START`, `H_PAGE_*` flags, fragment sizing, pkey bit placement, `pte_set_hidx`, simple `real_pte_t` helpers, THP stubs that mostly `BUG()` or return unsupported.

Dependencies: Shared hash headers/types and `mmu_psize_defs`.

Integration role: Specializes the generic hash MMU layer for the simpler 4K PTE format with hash slot encoded directly in PTE bits.

Risks: Explicitly no transparent hugepage support in this configuration; remap_4k_pfn is just regular `remap_pfn_range`. Consumers must not assume 64K-style subpage metadata exists.

Study notes: Compare with `hash-64k.h` to see why 64K pages need an auxiliary hidx store.
