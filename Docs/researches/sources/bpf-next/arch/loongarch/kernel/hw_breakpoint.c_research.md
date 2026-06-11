# Research: sources/bpf-next/arch/loongarch/kernel/hw_breakpoint.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/hw_breakpoint.c`
Purpose: perf/hw-breakpoint backend for LoongArch execution breakpoints and watchpoints. Important symbols are per-CPU slot arrays `bp_on_reg`/`wp_on_reg`, CSR register dispatchers `read_wb_reg`/`write_wb_reg`, `arch_install_hw_breakpoint`, `arch_uninstall_hw_breakpoint`, `hw_breakpoint_arch_parse`, `breakpoint_handler`, `watchpoint_handler`, and `hw_breakpoint_thread_switch`. Dependencies include arch-specific breakpoint encoding (`encode_ctrl_reg`, `counter_arch_bp`), perf events, task thread flags like `TIF_LOAD_WATCH`/`TIF_SINGLESTEP`, and watch CSR fields. Integration role: maps generic perf and ptrace breakpoint requests onto hardware slots and exception handling. Risks/study notes: slot management is per-CPU and uses `boot_cpu_data.watch_*reg_count`; `update_bp_registers()` toggles enable bits in-place and contains duplicated execute-write path that merits scrutiny, and userspace/kernel address classification depends on length-adjusted `TASK_SIZE` crossing.
