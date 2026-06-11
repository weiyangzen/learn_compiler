# Research: sources/bpf-next/arch/mips/include/asm/pgtable-64.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/pgtable-64.h`
- Purpose: 64-bit MIPS page-table geometry and helper definitions for 2/3/4-level layouts, plus swap encoding.
- Key symbols: computed `PMD_SHIFT/PUD_SHIFT/PGDIR_SHIFT`, table orders by page size and VA width, local definitions of `pud_t`/`pmd_t` when levels are not folded, invalid table sentinels, `pte_pfn`/`pfn_pte`, and `mk_swap_pte()` with `__swp_*`.
- Dependencies/integration/risk: heavily config-driven by `CONFIG_PGTABLE_LEVELS`, page size, and `CONFIG_MIPS_VA_BITS_48`; feeds generic MM code and kernel/user VA layout. Risk is subtle address-space math: folding rules and table orders directly determine VA coverage and must match the rest of the MMU/TLB implementation.
