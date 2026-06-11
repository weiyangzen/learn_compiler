# Research: sources/bpf-next/arch/arm64/kernel/hw_breakpoint.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/hw_breakpoint.c`
Purpose: unified arm64 hardware breakpoint/watchpoint backend for perf/ptrace/debug exceptions. Core symbols are per-CPU slot arrays `bp_on_reg[]` / `wp_on_reg[]`, generic register accessors `read_wb_reg()/write_wb_reg()`, parsing/build helpers `hw_breakpoint_arch_parse()`, control path `hw_breakpoint_control()`, and exception handlers `do_breakpoint()`, `do_watchpoint()`, `try_step_suspended_breakpoints()`. Dependencies include debug monitor enable/disable logic, perf event callbacks, ptrace/compat rules, CPU hotplug/PM restore, and arch debug register encodings. Integration role: it maps generic breakpoint requests into real BRP/WRP resources and manages single-step emulation after hits. Risks are watchpoint address ambiguity, compat alignment quirks, EL0/EL1 privilege separation, and per-task stepping state races across exceptions or context switches. Study notes: understand slot allocation and `toggle_bp_registers()` before reading hit handling.
