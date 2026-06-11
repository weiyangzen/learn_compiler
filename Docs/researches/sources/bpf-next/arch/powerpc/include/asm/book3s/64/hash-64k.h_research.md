# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-64k.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hash-64k.h`
Purpose: Hash-MMU page-table geometry and helpers for 64-bit systems using 64K base pages, including mixed 4K subpage handling.

Important symbols/configuration: `H_PAGE_COMBO`, `H_PAGE_4K_PFN`, `H_PAGE_HASHPTE`, hidx packing macros (`HIDX_*`), `__real_pte`, `pte_set_hidx`, `hash__remap_4k_pfn`, THP/hugetlb support helpers and slot-array accessors.

Dependencies: Shared hash MMU and page-size definitions; optional THP/HUGETLB configs.

Integration role: Extends generic hash MMU with a two-half PTE-page format storing both PTEs and per-subpage HPTE slot metadata, enabling 64K Linux pages backed by smaller HW pages.

Risks: Memory-ordering between hidx store and PTE store is explicit (`smp_wmb`/`smp_rmb`); any misuse corrupts hash slot tracking. Many helper invariants rely on 64K table layout and deposited side storage.

Study notes: This is one of the most format-specific headers in the set; subpage iteration macros are central.
