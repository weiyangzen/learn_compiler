# Research: sources/bpf-next/arch/mips/include/asm/pgtable-32.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pgtable-32.h`
- Purpose: 32-bit MIPS page-table geometry, PFN encoding, invalid-table semantics, and swap-entry encoding.
- Key symbols: `PGDIR_SHIFT`, `PTRS_PER_PGD/PTE`, `invalid_pte_table`, `pmd_none/bad/present/clear`, `pte_pfn`/`pfn_pte` variants for XPA, 36-bit phys, or plain 32-bit, plus architecture-specific `__swp_*` encodings.
- Dependencies/integration/risk: depends on page-size, huge-TLB, XPA, and CPU/TLB config macros; consumed by generic MM and MIPS TLB code. Highest risk is config-dependent bit layout: swap encoding and PFN packing differ materially across `CONFIG_XPA`, `CONFIG_PHYS_ADDR_T_64BIT`, and `CONFIG_CPU_R3K_TLB`.
