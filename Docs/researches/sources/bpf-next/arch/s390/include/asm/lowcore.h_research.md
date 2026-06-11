# Research: sources/bpf-next/arch/s390/include/asm/lowcore.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/lowcore.h`
Defines the packed 8KB `struct lowcore`, the per-CPU low-memory architecture anchor for interrupt old/new PSWs, timers, stacks, task pointers, softirq/preempt fields, save areas, machine-check state, IPL/os-info pointers, and more. `get_lowcore()` and assembly macros `GET_LC`/`STMG_LC` use `ALTERNATIVE` patching to support relocated lowcore via `MFEATURE_LOWCORE`; `set_prefix()` programs the prefix register. Integration is pervasive across s390 arch code; risks are extreme ABI/layout sensitivity, dual access mode (address 0 vs alternate address), and reliance on fixed offsets from both C and assembly.
