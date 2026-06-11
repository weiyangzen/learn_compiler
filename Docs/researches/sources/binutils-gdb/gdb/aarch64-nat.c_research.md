# Research: sources/binutils-gdb/gdb/aarch64-nat.c

Source group: `group-000273-6b469ffa4839`
Grouped report: `Docs/researches/groups/group-000273-6b469ffa4839_research.md`

## `sources/binutils-gdb/gdb/aarch64-nat.c`
Purpose: native AArch64 breakpoint/watchpoint support shared by native targets. It manages per-process debug-register mirror state and hooks common insert/remove logic into GDB.

Important symbols/configuration:
- `static std::unordered_map<pid_t, aarch64_debug_reg_state> aarch64_debug_process_state` stores per-process hardware debug state outside inferiors.
- State helpers: `aarch64_lookup_debug_reg_state`, `aarch64_get_debug_reg_state`, `aarch64_remove_debug_reg_state`.
- Hardware capability gate: `aarch64_can_use_hw_breakpoint` checks `aarch64_num_wp_regs` / `aarch64_num_bp_regs` and intentionally returns `1` once the class is supported, because overlap sharing is delegated to lower-level logic.
- Breakpoint/watchpoint entry points call `aarch64_handle_breakpoint` / `aarch64_handle_watchpoint` with the current `inferior_ptid.pid ()`.
- `add_show_debug_regs_command` adds a maintenance toggle for debug-register tracing.
- `aarch64_initialize_hw_point` registers that command.

Dependencies:
- Depends on `nat/aarch64-hw-point.h` for register-state type, capacity globals, region logic, low-level insert/remove handlers, and debug-display helpers.
- Uses `gdbarch_breakpoint_from_pc` to normalize instruction breakpoint placement.

Integration role:
- This is the shared native glue used by concrete AArch64 native targets to expose hardware break/watchpoint functionality without duplicating state management.

Risks:
- State is keyed only by `pid_t`; correctness depends on all lifecycle paths calling `aarch64_remove_debug_reg_state`.
- `can_use_hw_breakpoint` is intentionally optimistic; actual failure is deferred to lower layers.
- `cond` parameters for watchpoints are ignored here, so conditional handling must exist elsewhere or not be supported at this layer.

Study notes:
- Pair this file with `nat/aarch64-hw-point.h`/implementation to understand real slot packing, overlap sharing, and stop-detection behavior.
