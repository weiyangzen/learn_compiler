# Research: sources/bpf-next/arch/powerpc/include/asm/book3s/64/hugetlb.h

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/book3s/64/hugetlb.h`
Purpose: 64-bit Book3S hugetlb helpers bridging radix vs hash semantics and supported hugepage sizes.

Important symbols/configuration: `hstate_get_psize`, `gigantic_page_runtime_supported`, `check_and_get_huge_psize`, `flush_hugetlb_page`, `arch_has_huge_bootmem_alloc`, prot-commit prototypes.

Dependencies: Firmware feature detection, radix mode detection, `mmu_psize_defs`.

Integration role: Encodes which hugepage sizes are legal in each translation mode and exposes flush/update hooks for hugetlb operations.

Risks: Runtime support depends on LPAR/hash-vs-radix mode; wrong size validation would let unsupported hugepages enter page tables.

Study notes: The hash/radix split is explicit: radix supports 2M/1G, hash supports 16M/16G.
