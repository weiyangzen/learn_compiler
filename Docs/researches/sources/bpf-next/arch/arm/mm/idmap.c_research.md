# Research: sources/bpf-next/arch/arm/mm/idmap.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/idmap.c`
Purpose: construction and activation of an identity-mapped page table used during reboot/CPU reset paths. Important symbols/config: global `idmap_pgd`, `arch_phys_to_idmap_offset`, mapping builders `idmap_add_pmd()`, `idmap_add_pud()`, `identity_mapping_add()`, init hook `init_static_idmap()`, and runtime switch `setup_mm_for_reboot()` which installs `idmap_pgd`, flushes branch predictor state, and flushes TLBs when ASIDs exist. Integration/risk/study notes: depends on `__idmap_text_*` linker symbols and page-table constructors; risks are mostly around preserving the kernel image mapping while creating identity sections and ensuring this limited page table only covers the code actually used after the switch.
