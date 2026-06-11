# Research: sources/binutils-gdb/gdb/nat/loongarch-hw-point.c

Source group: `group-000333-478c15ea55de`
Grouped report: `Docs/researches/groups/group-000333-478c15ea55de_research.md`

## `sources/binutils-gdb/gdb/nat/loongarch-hw-point.c`
- Purpose: architecture-generic LoongArch bookkeeping for hardware breakpoints and watchpoints, including register-slot allocation, refcounting, and trap-address matching.
- Important symbols/configuration: global capacities `loongarch_num_bp_regs`/`loongarch_num_wp_regs`; control-word encoder `loongarch_point_encode_ctrl_reg`; insert/remove helpers; public APIs `loongarch_handle_breakpoint`, `loongarch_handle_watchpoint`, `loongarch_any_set_debug_regs_state`, `loongarch_region_ok_for_watchpoint`, `loongarch_stopped_data_address`.
- Dependencies/integration: relies on `loongarch_debug_reg_state` and Linux-specific notifier `loongarch_notify_debug_reg_change` from the companion header/implementation.
- Risks/study notes: control encoding is tightly coupled to LoongArch hardware semantics. Slot matching uses exact `(addr, ctrl)` identity plus refcounts, so inconsistent address canonicalization would duplicate entries.
