# Research: sources/bpf-next/arch/arm/kernel/kgdb.c

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/kgdb.c`
- Purpose: ARM KGDB backend covering register layout, breakpoint trap hooks, exception handoff, and software breakpoint patching.
- Important symbols/config: `dbg_reg_def[]`, `dbg_get_reg()`, `dbg_set_reg()`, `sleeping_thread_to_gdb_regs()`, `kgdb_arch_handle_exception()`, undef hooks for breakpoint opcodes, `arch_kgdb_ops.gdb_bpt_instr`.
- Dependencies: die notifier chain, undef-instruction hooks, text patching, `pt_regs` layout.
- Integration role: lets KGDB inspect/edit regs, trap into debugger on KGDB opcodes, and plant/remove software breakpoints in stopped kernels.
- Risks: compiled breakpoints need PC advance tracking via `compiled_break`; patching assumes `BREAK_INSTR_SIZE == sizeof(int)`.
- Study notes: FPA registers are exposed as zero/unimplemented placeholders in the GDB register map.
