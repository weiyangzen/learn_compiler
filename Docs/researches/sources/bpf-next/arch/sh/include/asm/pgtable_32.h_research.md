# Research: sources/bpf-next/arch/sh/include/asm/pgtable_32.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/pgtable_32.h`
- Purpose/key symbols: Detailed SH PTE encoding layer. Defines legacy and extended PTE bits, page protection macros (`PAGE_*`), `set_pte`, PFN/PMD constructors, dirty/young/write helpers, `pte_modify`, swap-entry encoding, and exclusive swap marker handling.
- Dependencies/integration/risks: Central MM ABI for both classic and X2TLB modes, with many config splits for CPU family, page size, hugepage size, MMU presence, and 29-bit PCC attributes. Risks are high: binary page-table format, swap encoding, and permission bits are architecture-critical and easy to break with incorrect bit reuse.
