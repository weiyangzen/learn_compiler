# Research: sources/bpf-next/arch/x86/include/asm/pgtable_32_areas.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_32_areas.h`
Defines 32-bit virtual layout subregions: `VMALLOC_START/END`, `PKMAP_BASE`, `LDT_BASE_ADDR`, `CPU_ENTRY_AREA_BASE`, `MODULES_*`, and `MAXMEM`. Depends on `cpu_entry_area` sizing and `CONFIG_X86_PAE`/`CONFIG_HIGHMEM`. Integration role: address-space carving for vmalloc, kmap, LDT, and per-CPU entry areas. Risk: layout math is PMD-aligned and coupled to fixmap totals; `MODULES_LEN` appears negative as written (`VADDR - END`), so consumers likely rely on signed/interpretive context elsewhere.
