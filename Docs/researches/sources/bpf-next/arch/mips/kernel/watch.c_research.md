# Research: sources/bpf-next/arch/mips/kernel/watch.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/watch.c`
- Purpose: save/restore/probe CPU watchpoint registers for thread debug state.
- Important symbols/config: `mips_install_watch_registers()`, `mips_read_watch_registers()`, `mips_clear_watch_registers()`, `mips_probe_watch_registers()`. Limits active install/readback to four watch registers, but probes up to eight.
- Dependencies/integration: uses `current_cpu_data.watch_reg_*`, thread watch state in `task_struct`, and CP0 watch register accessors/hazards.
- Risks/study notes: probing logic depends on reading back writable mask bits and `MIPS_WATCHHI_M` chaining. Release-1 pathological fallback in `mips_read_watch_registers()` is important for debugger semantics.
