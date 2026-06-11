# Research: sources/binutils-gdb/gdb/linux-fork.c

Source group: `group-000323-40f0ad0e6081`
Grouped report: `Docs/researches/groups/group-000323-40f0ad0e6081_research.md`

## `sources/binutils-gdb/gdb/linux-fork.c`
- Purpose: Linux-native checkpoint/fork management for GDB. It tracks forked inferiors, preserves/restores debugger-visible execution state, and exposes CLI commands like `checkpoint`, `restart`, `delete checkpoint`, `detach checkpoint`, and `info checkpoints`.
- Important symbols:
  `fork_info` stores per-checkpoint process identity, saved registers, saved PC, and file descriptor offsets; `checkpoint_inferior_data` stores per-inferior fork lists and numbering; `fork_save_infrun_state`/`fork_load_infrun_state` serialize runtime state; `linux_fork_context`, `linux_fork_mourn_inferior`, `linux_fork_detach`, `linux_fork_killall` manage lifecycle; `scoped_switch_fork_info` temporarily swaps checkpoint contexts.
- Dependencies/integration: heavily integrated with `linux_nat_target`, ptrace, thread/inferior management, register cache, breakpoint insertion/removal, `/proc/<pid>/fd`, inferior calls (`call_function_by_hand`, `find_function_in_inferior`), and CLI/UI output. It depends on single-threaded checkpoint creation and on native Linux process semantics.
- Behavior/configuration notes: checkpoints are per inferior, IDs may be `Num` or `Inf.Num`, and the first real checkpoint causes the current inferior to be inserted as synthetic checkpoint `0`. File descriptor offsets are restored via inferior `lseek` calls; context switches remove/reinsert breakpoints around register/process swaps.
- Risks: state preservation is partial and Linux-specific. Saving file positions via `/proc/.../fd` plus inferior `lseek` is fragile for unusual FDs or side-effectful descriptors. Context switching is explicitly unsafe from a running checkpoint in some cases. Error handling in destructor-based restoration downgrades failures to warnings/quit flags, which avoids throws but can leave partially restored state.
- Study notes: follow command path `checkpoint_command` -> `add_fork`/`fork_save_infrun_state`, then `restart_command` -> `linux_fork_context`. The RAII helper `scoped_switch_fork_info` is central for temporary cross-checkpoint inferior calls like `waitpid`.
