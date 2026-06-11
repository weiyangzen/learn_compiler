# Research: sources/binutils-gdb/gdb/gdbthread.h

Source group: `group-000311-2684232dd854`
Grouped report: `Docs/researches/groups/group-000311-2684232dd854_research.md`

## `sources/binutils-gdb/gdb/gdbthread.h`
Purpose: central thread/inferior execution model for GDB’s process layer. This header defines the public thread object shape, lifecycle APIs, execution-state enums, iteration helpers, and RAII utilities used by infrun/CLI/MI/target code to track user-visible and internal thread state.

Important symbols/configuration:
- `debug_threads` and `threads_debug_printf`: opt-in debug tracing for thread creation/deletion paths.
- `thread_state` vs `thread_int_state`: explicit split between frontend-visible state (`THREAD_STOPPED`, `THREAD_RUNNING`, `THREAD_EXITED`) and infrun/target coordination state (`THREAD_INT_RESUMED_PENDING_STATUS` is the notable extra state for deferred waitstatus processing).
- `thread_control_state`: per-thread stepping/finish/infcall state. Key members are `step_resume_breakpoint`, `single_step_breakpoints`, step range fields, `step_frame_id`, `trap_expected`, `currently_stepping`, `stop_bpstat`, and `m_step_start_function` helpers.
- `thread_suspend_state`: cached stop metadata, especially `waitstatus`, `waitstatus_pending_p`, `stop_signal`, `stop_reason`, and optional `stop_pc`.
- `thread_info`: intrusive-list + intrusive-refcount thread object with IDs (`global_num`, `per_inf_num`), owner inferior, name, control/suspend state, pending-follow state, per-target private data (`priv`), branch trace state, stack temporaries, step-over queue membership, displaced stepping state, and FSM ownership (`m_thread_fsm`).
- RAII helpers: `scoped_restore_current_thread` preserves inferior/thread/frame/language selection; `enable_thread_stack_temporaries` toggles per-thread temporary-value capture.
- Iteration/range helpers: `all_threads`, `all_non_exited_threads`, `all_threads_safe`, `for_each_thread`, `find_thread`.
- Lifecycle and state APIs: `add_thread*`, `delete_thread*`, `set_thread_exited`, `set_state`, `set_internal_state`, `finish_thread_state`, `set_stop_requested`, `delete_exited_threads`, step-over chain helpers, register-access guards.

Dependencies:
- Pulls in breakpoints, frames, UI output, branch tracing, waitstatus/target abstractions, CLI utils, refcounting, intrusive lists, displaced stepping, thread FSMs, and language restore support.
- Forward-declared `inferior` and `process_stratum_target` show this header sits between generic GDB core and target/process-stratum code.

Integration role:
- This is the shared contract for thread bookkeeping across CLI/MI selection, target event delivery, stepping, stop handling, and deferred execution command completion.
- The split between user and internal state is critical for non-user-visible stops while a thread is notionally “running”.
- Pending waitstatus handling and `resumed_with_pending_wait_status_node` connect thread objects directly to process-stratum scheduling/event queues.
- The intrusive refcount/list design makes thread lifetime depend on selection state, list membership, and temporary strong refs used by restore scopes.

Risks:
- The API relies on many state invariants enforced only by comments/asserts: `stop_pc()` requires `has_value()`, pending waitstatus getters/setters require exact preconditions, FSM setter forbids replacement, and user code must distinguish `THREAD_STOPPED` from “not running”.
- Thread deletion is intentionally deferred for non-deletable selected/restored threads; misuse of weak references could observe exited-but-still-listed objects.
- Several fields are mutable flags rather than encapsulated transitions (`stepped_breakpoint`, `stepping_over_watchpoint`, `step_after_step_resume_breakpoint`), which increases coupling with infrun logic.
- Safe iteration matters: comments explicitly forbid deletion inside `for_each_thread`; callers must use `all_threads_safe()`.

Study notes:
- Read `thread_info::set_internal_state`, `set_pending_waitstatus`, and deletion/selection implementations in the corresponding `.c/.cc` file first; that is where most invariants become concrete.
- Track how `THREAD_INT_RESUMED_PENDING_STATUS` flows into `finish_thread_state`; that state is the subtle piece of the execution model.
- The header is unusually rich in comments; many are effectively correctness rules, not just documentation.
