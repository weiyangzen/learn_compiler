# Research: sources/bpf-next/arch/x86/include/asm/pgtable-invert.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable-invert.h`
Provides the shared inverted-PFN logic for PROT_NONE/non-present entries: `__pte_needs_invert()`, `protnone_mask()`, and `flip_protnone_guard()`. Integration role: speculation-hardening/data-format helper used by PAE and 64-bit page-table code. Risk: toggling inversion only on NONE<->!NONE transitions is subtle but required to keep `pte_pfn()` reversible.
