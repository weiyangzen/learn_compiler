# Research: sources/bpf-next/arch/x86/include/asm/pgtable-2level_types.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/pgtable-2level_types.h`
Defines 2-level paging types (`pte_t` union, scalar `*val_t`) and geometry constants such as `PGDIR_SHIFT=22`, `PTRS_PER_PGD=1024`, and `PGD_KERNEL_START`. Integration role: compile-time type/layout layer for non-PAE 32-bit paging. Risk: `pte_t` exposes both `pte` and `pte_low`; code using the layout is tightly coupled to 32-bit ABI.
