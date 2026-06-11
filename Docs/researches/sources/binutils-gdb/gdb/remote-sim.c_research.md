# Research: sources/binutils-gdb/gdb/remote-sim.c

Source group: `group-000347-4819a69ef564`
Grouped report: `Docs/researches/groups/group-000347-4819a69ef564_research.md`

## `sources/binutils-gdb/gdb/remote-sim.c`

Purpose: implements GDB’s built-in simulator target (`target sim`). It bridges GDB’s target interface to the simulator API (`sim_open`, `sim_resume`, `sim_read`, register access, memory map, command passthrough).

Important symbols/configuration:
- `sim_inferior_data`: per-inferior state containing simulator descriptor, synthetic `ptid`, loaded-program flag, pending resume signal/step mode.
- `next_pid` / `INITIAL_PID`: synthetic PID allocation for simulator inferiors.
- `gdbsim_target`: concrete target class deriving from `memory_breakpoint_target<process_stratum_target>`.
- `gdbsim_is_open`, `sim_argv`: module-global lifecycle state for simulator connection and persistent open arguments.
- `gdb_callback`: host callback table passed into simulator instances; initialized by `init_callbacks`.

Dependencies and integration role:
- Heavy integration with GDB target/inferior/thread infrastructure (`inferior`, `ptid_t`, `regcache`, `target_waitstatus`, breakpoint insertion, `inferior_appeared`, `generic_mourn_inferior`).
- Heavy integration with simulator API (`sim_open/close/load/create_inferior/resume/stop_reason/read/write/fetch_register/store_register/info/memory_map/do_command/complete_command`).
- `gdbsim_target_open` registers the target session, synthesizes simulator argv from GDB state (`--sysroot`, selected endianness, selected architecture), opens the first simulator instance, and pushes the target.
- `INIT_GDB_FILE (remote_sim)` registers the target and `sim` command.

Behavioral highlights:
- Multiple inferiors are supported only if the underlying simulator returns distinct `SIM_DESC`s; otherwise the code errors out to prevent shared-state aliasing.
- Register access uses `gdbarch_register_sim_regno` translation and supports “ignore” / “does not exist” cases.
- Memory transfers go through `sim_read`/`sim_write`, but only after a program is loaded.
- `wait` installs a temporary SIGINT handler that calls `interrupt()`, then resumes the sim and converts simulator stop reasons into GDB wait statuses.

Risks / edge cases:
- Global `sim_argv` and `gdbsim_is_open` mean target open/close behavior is centralized and stateful.
- `wait` comments admit lack of multi-inferior concurrent execution support; `minus_one_ptid` collapses to current inferior.
- `interrupt()` iterates `all_inferiors()` rather than `all_inferiors(this)`, which is broader than some other methods and worth checking in context.
- Simulator command passthrough invalidates registers conservatively with `registers_changed()`, implying commands may arbitrarily mutate target state.
- Signal handling in `wait` mixes `sigaction` and fallback `signal`; portability behavior matters here.

Study notes:
- The file is best read as three layers:
  1. Per-inferior simulator lifecycle (`sim_inferior_data`, `get_sim_inferior_data`).
  2. `target_ops` overrides in `gdbsim_target`.
  3. Host callback glue and CLI plumbing.
- The key architectural tension is that GDB supports multiple inferiors/threads, while many simulators are single-instance/single-thread abstractions; much of the code exists to bridge that mismatch safely.
