# Research: sources/bpf-next/arch/sparc/mm/init_64.h

Source group: `group-000895-46624281c99c`
Grouped report: `Docs/researches/groups/group-000895-46624281c99c_research.md`

## `sources/bpf-next/arch/sparc/mm/init_64.h`
Small header exposing sparc64 MM-init globals and interfaces to assembly and other C files. It declares `kern_linear_pte_xor`, kernel context globals, `prom_trans[]`, `kern_locked_tte_data`, `prom_world()`, and `mmu_info()`.

Its integration role is symbol-sharing across the sparc64 MM/TLB/assembly boundary. Study note: comments explicitly say many non-static definitions exist primarily so assembler can access them.
