# Research: sources/bpf-next/arch/m68k/include/asm/virtconvert.h

Source group: `group-000761-0c17bbb7cc01`
Grouped report: `Docs/researches/groups/group-000761-0c17bbb7cc01_research.md`

## `sources/bpf-next/arch/m68k/include/asm/virtconvert.h`
Purpose: inline `virt_to_phys/phys_to_virt` wrappers over `__pa/__va`. Key symbols: those helpers plus `virt_to_bus` alias on Amiga/VME. Integration/risk/study: small utility layer used widely by allocator, paging, and driver code.
