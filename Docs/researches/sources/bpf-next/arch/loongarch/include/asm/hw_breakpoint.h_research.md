# Research: sources/bpf-next/arch/loongarch/include/asm/hw_breakpoint.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/hw_breakpoint.h`
Defines hardware breakpoint/watchpoint state and CSR accessor conventions. Important symbols are `arch_hw_breakpoint_ctrl`, breakpoint type/length encodings, CSR virtual numbering, `LOONGARCH_CSR_WATCH_{READ,WRITE}` macros, and helpers like `encode_ctrl_reg()` plus `get_num_brps()/get_num_wrps()`. Integration is perf/ptrace watchpoint support; the file warns implicitly that changing max slot counts requires matching accessor updates.
