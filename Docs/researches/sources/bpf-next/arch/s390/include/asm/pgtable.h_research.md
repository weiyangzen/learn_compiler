# Research: sources/bpf-next/arch/s390/include/asm/pgtable.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/pgtable.h`
Primary s390 page-table semantics header. It defines hardware/software PTE bits, region/segment entry formats, ASCE fields, address-space geometry, folding rules, protection constants, all present/none/swap/leaf/query helpers, PTE/PMD/PUD modification rules, TLB/dat invalidation primitives (`ipte`, `idte`, `rdp`, `cspg`, `crdte`), transparent hugepage hooks, swap-entry encoding for both PTEs and RSTEs, and virtual-mapping helpers. Integration spans the entire MM subsystem plus UV/protected guests, KMSAN, THP, hugetlb, page-table check, and VMALLOC/module layout; the biggest risks are the nontrivial present/invalid semantics, config-dependent secure-page teardown paths, and the large amount of inline hardware-facing logic that must stay consistent with s390 DAT rules.
