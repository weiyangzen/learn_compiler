# Research: sources/bpf-next/arch/x86/include/asm/pgtable_64_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_64_types.h`
Defines 64-bit page-table scalar/struct types, runtime LA57 state (`__pgtable_l5_enabled`, `pgdir_shift`, `ptrs_per_p4d`), geometry constants, and the canonical 64-bit memory map regions for guard hole, LDT, vmalloc, vmemmap, modules, EFI, CPU entry area, and KMSAN vmalloc metadata. Integration role: authoritative address-map constants for x86_64. Risk/study note: many “constants” depend on runtime LA57/KASLR/KMSAN, so tooling must not assume fixed addresses beyond the documented formulas.
