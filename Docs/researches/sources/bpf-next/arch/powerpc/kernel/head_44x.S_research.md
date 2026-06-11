# Research: sources/bpf-next/arch/powerpc/kernel/head_44x.S

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/head_44x.S`
Purpose: 44x/47x Book E kernel entry, MMU/TLB bootstrap, exception vectors, and fast TLB-miss refill paths. Important symbols include `_start`, `init_cpu_state`, `interrupt_base`, `finish_tlb_load_44x`, `finish_tlb_load_47x`, and `head_start_common`; config forks include `CONFIG_RELOCATABLE`, `CONFIG_DYNAMIC_MEMSTART`, `CONFIG_PPC_47x`, `CONFIG_SMP`, and early-debug options. Dependencies/integration: `head_booke.h` exception macros, runtime relocation, page-table layout constants, IVOR programming, and machine/MMU C init; risks are dense hand-coded TLB permission logic, per-core differences between 44x and 47x, and assumptions about early mappings and temporary stacks.
