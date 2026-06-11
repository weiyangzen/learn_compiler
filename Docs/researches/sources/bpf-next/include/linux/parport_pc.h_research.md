# Research: sources/bpf-next/include/linux/parport_pc.h

Source group: `group-003795-c6a786e4fa55`
Grouped report: `Docs/researches/groups/group-003795-c6a786e4fa55_research.md`

## `sources/bpf-next/include/linux/parport_pc.h`
Purpose: x86/PC-style parallel-port register definitions and inline hardware access helpers. Important symbols are the register address macros (`DATA`, `STATUS`, `CONTROL`, `ECONTROL`, etc.), `struct parport_pc_private`, VIA-specific config data, and control/data-direction helpers like `__parport_pc_frob_control()` and `parport_pc_data_reverse()`. Dependency is `asm/io.h`; integration role is the fast-path backend used by `parport.h` when `CONFIG_PARPORT_PC` is active. Risks/study notes: helpers maintain a software shadow of control register bits and mask writes by hardware capability, so direct register writes outside this API would desynchronize state.
