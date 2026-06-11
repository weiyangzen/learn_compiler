# Research: sources/bpf-next/arch/x86/include/asm/pgtable_32_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable_32_types.h`
Small selector header for 32-bit pgtable type families, defining `PMD_SIZE/MASK` under PAE, `pgtable_l5_enabled() == 0`, and `PGDIR_SIZE/MASK`. Integration role: uniform type/geometry surface for 32-bit code regardless of PAE mode.
