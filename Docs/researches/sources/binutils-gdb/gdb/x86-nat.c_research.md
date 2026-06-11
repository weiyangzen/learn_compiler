# Research: sources/binutils-gdb/gdb/x86-nat.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-nat.c`
- Purpose: generic native x86 hardware breakpoint/watchpoint manager shared by multiple OS backends.
- Important symbols: global `x86_dr_low` holds OS-specific low-level callbacks; `x86_debug_process_state` stores per-process `x86_debug_reg_state`; `x86_insert_watchpoint`, `x86_remove_watchpoint`, `x86_insert_hw_breakpoint`, `x86_stopped_*` forward to `nat/x86-dregs` logic using the current process mirror; `x86_set_debug_register_length` finalizes backend registration and exposes `maint set/show show-debug-regs`.
- Dependencies/integration: every nat x86 backend must populate `x86_dr_low`; per-process state is keyed by PID rather than inferior because fork children/checkpoints can outlive inferior binding.
- Risks: `x86_cleanup_dregs` only forgets the current inferior PID, so lifecycle correctness depends on backends also calling `x86_forget_process` for detached children; support limits are intentionally optimistic (`x86_can_use_hw_breakpoint` always returns 1).
- Study notes: this is the policy/core layer; OS files only provide the raw DR read/write/control operations.
