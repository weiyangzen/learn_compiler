# Research: sources/bpf-next/arch/nios2/kernel/setup.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/kernel/setup.c`
Purpose: main arch boot/setup path after early assembly. Key pieces are `copy_exception_handler()`, `copy_fast_tlb_miss_handler()`, `nios2_boot_init()`, lowmem bound helpers, and `setup_arch()` orchestrating memblock, FDT, CPU info, MMU, exception vectors, and paging. Integration role: transitions from early boot to fully initialized arch state; risks: runtime code copying into exception vectors must flush caches correctly, and command-line/DTB precedence is config-sensitive.
