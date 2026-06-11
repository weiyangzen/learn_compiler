# Research: sources/bpf-next/arch/sparc/include/asm/pgtable_32.h

Source group: `group-000886-4b1278906400`
Grouped report: `Docs/researches/groups/group-000886-4b1278906400_research.md`

## `sources/bpf-next/arch/sparc/include/asm/pgtable_32.h`
Purpose: full SRMMU page-table model for sparc32, including layout constants, PTE/PMD/PUD operations, swap encoding, IO-space PFN tagging, and TLB-access-flag update behavior. Important symbols include `srmmu_swap()` for atomic PTE updates, `PAGE_*` aliases to SRMMU protections, `MK_IOSPACE_PFN`/`GET_IOSPACE`, `__swp_*`, and `ptep_set_access_flags`; dependencies span `pgtsrmmu.h`, `cpu_type.h`, `oplib.h`, and TLB flush APIs. Integration role is central MM ABI for sparc32; risks are the mixed device-memory encodings, nocache address translation helpers, and architecture-specific swap/PFN packing that generic code must respect exactly.
