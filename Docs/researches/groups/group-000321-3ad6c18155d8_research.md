## `sources/binutils-gdb/gdb/infcmd.c`
Purpose: main CLI implementation for inferior execution control in GDB: `run`/`start`/`starti`, `continue`, stepping (`step`/`next`/`stepi`/`nexti`), `finish`, `until`, `advance`, `jump`, signal delivery, attach/detach-adjacent helpers, environment/TTY/CWD/args handling, register display, and `info program` / `info proc`. It also owns key global execution state exported via `inferior.h`: `inferior_ptid`, `stop_stack_dummy`, `stopped_by_random_signal`, plus `finish_print`.

Important symbols/configuration:
- `ERROR_NO_INFERIOR` gates commands on `target_has_execution()`.
- Argument/launch config: `set_tty_value`, `set_args_value`, `set_cwd_value`, `get_complete_args`, `args_complete_p`, `strip_bg_char`.
- Launch flow: `kill_if_already_running`, `prepare_execution_command`, `run_command_1`, `post_create_inferior`, `setup_inferior`.
- Async/thread-state orchestration uses `scoped_disable_commit_resumed`, `scoped_finish_thread_state`, `clear_proceed_status`, `proceed`, `normal_stop`, `inferior_event_handler`.
- Step/finish are state-machine driven through `thread_fsm` subclasses: `step_command_fsm`, `until_next_fsm`, `finish_command_fsm`.
- `finish_command_fsm` captures return metadata in `return_value_info`; `get_return_value` and `print_return_value` bridge ABI-specific return conventions through `gdbarch_return_value_as_value`.
- `INIT_GDB_FILE (infcmd)` registers all CLI commands and `set/show` settings, including `set print finish`.

Dependencies/integration:
- Heavy integration with `infrun`, thread control, breakpoint machinery, frame/symbol lookup, solib loading, target async support, terminal ownership, and architecture hooks (`gdbarch_*`).
- Uses observer hooks like `gdb::observers::inferior_created`.
- `info proc` dispatches first to target-specific `target_info_proc`, then falls back to `gdbarch_info_proc`.

Risks:
- Command behavior is deeply mode-dependent (`non_stop`, reverse execution, async/background `&`, traceframe mode); regressions here can be subtle.
- `args_complete_p` is host-sensitive (`#ifndef _WIN32` for single quotes), so quoting semantics are intentionally imperfect across target/host combinations.
- `prepare_one_step` mixes line tables, inline-frame state, and ABI stepping heuristics; missing debug info and compiler bugs are explicitly worked around.
- Attach/run flows depend on correct target push/pop and stop-state transitions; misuse can leave wrong thread states or terminal ownership.

Study notes:
- `run_command_1` is the central “start inferior” path.
- The `thread_fsm` subclasses are the clearest entry points for understanding multi-event stepping/finish behavior.
- `post_create_inferior` is the shared post-attach/post-run synchronization hook: target description, stop PC, solibs, watchpoint promotion.
- Selftest coverage here is minimal: only `args_complete_p`.

## `sources/binutils-gdb/gdb/inferior-iter.h`
Purpose: lightweight iterator/range adapters over the global inferior list, including filtered and deletion-safe variants for range-for usage.

Important symbols/configuration:
- `all_inferiors_iterator` walks the intrusive inferior list, optionally filtered by `process_stratum_target *m_proc_target`.
- `exited_inferior_filter` treats `pid != 0` as “non-exited”.
- Type aliases:
  - `all_inferiors_range`
  - `all_non_exited_inferiors_iterator` / `_range`
  - `all_inferiors_safe_iterator` / `_safe_range`

Dependencies/integration:
- Built on `intrusive_list<inferior>`, `filtered_iterator`, and `basic_safe_iterator`.
- Included by `inferior.h` after `inferior` is defined, then wrapped by `all_inferiors()`, `all_non_exited_inferiors()`, `all_inferiors_safe()` helpers.

Risks:
- “Exited” is encoded only as `pid == 0`; callers must understand that lifecycle convention.
- `operator!=` compares only underlying intrusive iterators; correct because default-constructed end iterator is the sentinel pattern used here.
- Safe iteration protects deletion of the current inferior, not arbitrary concurrent mutation semantics.

Study notes:
- This header is infrastructure, but it explains many idioms in `inferior.c`/`inflow.c`, especially `for (inferior *inf : all_inferiors())`.
- The optional process-target filter is a key detail for per-connection enumeration.

## `sources/binutils-gdb/gdb/inferior.c`
Purpose: owns inferior object lifecycle, selection, list management, CLI for multi-inferior operations, and connection/program-space cloning/sharing behavior.

Important symbols/configuration:
- Globals: `inferior_list`, `highest_inferior_num`, `print_inferior_events`, `current_inferior_`.
- Lifecycle:
  - create: `add_inferior_silent`, `add_inferior`, `add_inferior_with_spaces`
  - reset-but-keep object: `exit_inferior`, `detach_inferior`
  - destroy: `delete_inferior`, `prune_inferiors`
- Selection/context: `current_inferior`, `set_current_inferior`, `switch_to_inferior_no_thread`, `maybe_switch_inferior`, `inferior_command`.
- Lookup/helpers: `find_inferior_id`, `find_inferior_pid`, `find_inferior_ptid`, `find_inferior_for_program_space`, `number_of_live_inferiors`.
- Target-stack management is on `inferior` methods: `push_target`, `unpush_target`, `pop_all_targets_*`, `process_target`.
- Multi-inferior commands:
  - `info inferiors`
  - `add-inferior`
  - `clone-inferior`
  - `remove-inferiors`
  - `detach inferiors`
  - `kill inferiors`
- Internal variable: `$_inferior` via `inferior_id_make_value`.

Dependencies/integration:
- Integrates with interpreters and observer notifications for add/remove/appear/disappear/clone events.
- Uses program spaces/address spaces, target connections, symbol loading (`exec_file_attach`, `symbol_file_add_main`), thread registry, and command option parsing.
- `clone_inferior_command` clones user-managed execution context: args, cwd, tty, selected environment mutations, target description, and program space.

Risks:
- Refcount semantics are nontrivial: inferiors are intrusive/refcounted, but list membership is also an implicit strong reference.
- `delete_inferior` must clear threads, notify, pop targets, and possibly delete `pspace` in the right order; wrong ordering would leak target refs or dereference invalid program-space state.
- `switch_to_inferior_and_push_target` conditionally reuses the current connection; sharing rules depend on target capabilities and user `-no-connection`.
- `clone_inferior_command` copies only user-set/unset env deltas, not a raw full environment snapshot.

Study notes:
- `initialize_inferiors` establishes the invariant that GDB always has at least one inferior.
- The distinction between `exit_inferior` and `delete_inferior` is central: exited inferiors can remain as inert objects until pruned or removed.
- `print_inferior` is the main view-model for CLI/MI inferior listing.

## `sources/binutils-gdb/gdb/inferior.h`
Purpose: primary public interface and data model for inferior state, execution control hooks, and cross-module contracts used by `infcmd.c`, `inflow.c`, target backends, and thread/frame code.

Important symbols/configuration:
- Global execution state and helpers:
  - `inferior_ptid`
  - `stop_stack_dummy`
  - `stopped_by_random_signal`
  - `print_inferior_events`
  - `prepare_execution_command`, `post_create_inferior`, `setup_inferior`, `continue_1`, `interrupt_target_1`
- Stop policy enum: `stop_kind` with `NO_STOP_QUIETLY`, `STOP_QUIETLY`, `STOP_QUIETLY_REMOTE`, `STOP_QUIETLY_NO_SIGSTOP`.
- Inferior-private target hook base: `private_inferior`.
- `inferior_control_state` currently tracks `stop_soon`.
- Core class `inferior` encapsulates:
  - target stack
  - thread list and `ptid_thread_map`
  - args/cwd/tty/env
  - program/address space, architecture, target description
  - attach/vfork/startup/setup flags
  - displaced stepping state
  - per-inferior registry
  - continuation queue for async completion
- RAII utilities:
  - `scoped_restore_current_inferior`
  - `scoped_restore_current_inferior_for_memory`
  - unique_ptr deleters for infcall suspend/control state

Dependencies/integration:
- Pulls in breakpoint, frame, target, thread, program-space, refcounting, intrusive list, registry, and iterator infrastructure.
- Defines inline global iteration helpers by including `inferior-iter.h` after the class definition.

Risks:
- This is a high-coupling header; changing field semantics affects many subsystems.
- `inferior::deletable()` is based on refcount only; callers must still respect current-selection and active-process rules.
- Several flags (`needs_setup`, `starting_up`, `in_initial_library_scan`, `pending_detach`) encode lifecycle phases that other code must honor before touching memory/registers.

Study notes:
- Read the `inferior` class comments closely: they explain why architecture and target stack are per-inferior rather than purely global or per-thread.
- The inline iteration helpers and RAII context switchers are foundational for safe inferior-aware code.

## `sources/binutils-gdb/gdb/inflow.c`
Purpose: Unix/native terminal and signal handoff layer for inferiors. It preserves/restores TTY state across inferior stop/resume, handles controlling-terminal changes for spawned inferiors, and routes Ctrl-C/job-control correctly.

Important symbols/configuration:
- Per-inferior terminal cache: `terminal_info` with `run_terminal`, `ttystate`, `process_group`, `tflags`.
- Global terminal snapshots:
  - `our_terminal_info`
  - `initial_gdb_ttystate`
  - `gdb_tty_state`
  - transient `inferior_thisrun_terminal`
- Public hooks used via target terminal API:
  - `child_terminal_init`
  - `child_terminal_inferior`
  - `child_terminal_ours`
  - `child_terminal_ours_for_output`
  - `child_terminal_save_inferior`
  - `child_terminal_info`
  - `child_interrupt`
  - `child_pass_ctrlc`
- Spawn/TTY setup path:
  - `new_tty_prefork`
  - `create_tty_session`
  - `new_tty`
  - `new_tty_postfork`
- SIGINT trap helpers for attached/rerouted inferiors: `set_sigint_trap`, `clear_sigint_trap`.

Dependencies/integration:
- Uses serial/TTY abstraction (`serial_*`), job control detection, inferior registry storage, target terminal state enums, observer cleanup (`inferior_exit` observer), and host syscalls (`fcntl`, `tcsetpgrp`, `setsid`, `ioctl`, `kill`).
- Stores its private per-inferior state via `registry<inferior>::key<terminal_info>`.

Risks:
- Behavior depends heavily on host features/macros (`HAVE_TERMIOS_H`, `HAVE_SETSID`, `TIOCSCTTY`, `__CYGWIN__`, `_WIN32`).
- Terminal-sharing detection is heuristic when direct inspection fails; fallback may wrongly assume shared input terminal.
- Foreground process-group handling is subtle in multi-inferior scenarios; comments explicitly note that the first resumed inferior’s settings can “win”.
- Signal forwarding differs between job-control and non-job-control environments; mistakes here can send SIGINT to GDB or the wrong process group.

Study notes:
- `sharing_input_terminal(inferior *)` is the key policy function for when GDB saves/restores terminal state.
- `child_terminal_inferior` vs `child_terminal_ours_1` defines the core state machine for terminal ownership.
- `copy_terminal_info`/`swap_terminal_info` matter for inferior cloning/switching flows even though they are small helpers.
