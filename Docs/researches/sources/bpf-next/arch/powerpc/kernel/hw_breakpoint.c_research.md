# Research: sources/bpf-next/arch/powerpc/kernel/hw_breakpoint.c

Source group: `group-000820-3e1ef571f66d`
Grouped report: `Docs/researches/groups/group-000820-3e1ef571f66d_research.md`

## `sources/bpf-next/arch/powerpc/kernel/hw_breakpoint.c`
Purpose: perf/ptrace-facing PowerPC hardware watchpoint management and exception handling. Important symbols are per-CPU `bp_per_reg`, `arch_install_hw_breakpoint()`, `arch_uninstall_hw_breakpoint()`, `hw_breakpoint_arch_parse()`, `hw_breakpoint_handler()`, `single_step_dabr_instruction()`, `thread_change_pc()`, and `hw_breakpoint_exceptions_notify()`; config/CPU variation appears in `dawr_enabled()`, `CONFIG_PPC_8xx`, and Power10 DD1 spurious-exception workarounds. Dependencies/integration: perf events, ptrace one-shot semantics, instruction decode/emulation (`wp_get_instr_detail`, `emulate_step`), die notifiers, and low-level breakpoint programming via `__set_breakpoint`; risks are single-step reinstallation races, instruction classes that cannot be emulated (`LARX/STCX`), and special handling for extraneous/spurious interrupts.
