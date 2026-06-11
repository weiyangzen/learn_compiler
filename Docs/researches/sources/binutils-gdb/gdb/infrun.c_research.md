# Research: sources/binutils-gdb/gdb/infrun.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/infrun.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/infrun.c/chunk-508c349b2dbf-00001-of-00002_research.md` |
| 2 | 262144-364911 | `Docs/researches/chunks/sources/binutils-gdb/gdb/infrun.c/chunk-508c349b2dbf-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-508c349b2dbf-00001-of-00002`

## `sources/binutils-gdb/gdb/infrun.c` (chunk 1/2)

**Purpose**
`infrun.c` is GDB’s target-independent run-control engine for inferiors. This chunk covers the core machinery for resuming, waiting, and reacting to inferior events across threads/processes, including breakpoints, signals, stepping, fork/vfork/exec, non-stop mode, async event delivery, and displaced stepping.

**Important symbols and configuration**
- Global mode/config flags:
  - `non_stop`, `observer_mode`, `disable_randomization`, `detach_fork`, `sched_multi`
  - `follow_fork_mode_string`, `follow_exec_mode_string`, `scheduler_mode`
  - `can_use_displaced_stepping`, `step_stop_if_no_debug`, `stop_on_solib_events`
- Async/event state:
  - `infrun_async_inferior_event_token`, `infrun_is_async`
  - `target_last_proc_target`, `target_last_wait_ptid`, `target_last_waitstatus`
  - `previous_thread`
- Signal policy tables:
  - `signal_stop`, `signal_print`, `signal_program`, `signal_catch`, `signal_pass`
- Step-over/displaced-step state:
  - `global_thread_step_over_list`
  - `step_over_info` plus helpers like `set_step_over_info`, `clear_step_over_info`
  - displaced-step flow: `use_displaced_stepping`, `displaced_step_prepare`, `displaced_step_finish`
- Main control/data structures:
  - `execution_control_state`
  - thread/inferior control fields such as `pending_follow`, `thread_waiting_for_vfork_done`, `vfork_parent`, `vfork_child`, `pending_detach`, `thread_fsm`, `control.*`

**Key behavior in this chunk**
- Resume/wait loop:
  - `proceed`, `resume`, `resume_1`, `do_target_resume`
  - `wait_for_inferior`, `fetch_inferior_event`, `do_target_wait`, `handle_inferior_event`
- Fork/vfork/exec handling:
  - `follow_fork_inferior`, `follow_fork`, `handle_vfork_done`, `handle_vfork_child_exec_or_exit`, `follow_exec`
  - vfork handling is careful about shared address spaces and temporarily disallowing breakpoint insertion.
- Step-over logic:
  - Centralized queueing via `global_thread_step_over_list`
  - Inline step-over vs displaced stepping are chosen per thread/target/capability.
- Displaced stepping:
  - Uses `gdbarch`/target callbacks to copy an instruction to a scratch area, single-step there, then fix up state.
  - Explicitly disabled in some cases: recording, prior failure, unsupported target, signal delivery ambiguity.
- Stop processing:
  - `handle_signal_stop` and `process_event_stop_test` classify breakpoint/watchpoint/signal stops and decide whether to stop user-visible execution or transparently continue.
- Commit-resumed support:
  - `scoped_disable_commit_resumed` / `scoped_enable_commit_resumed` coordinate delayed target-side “resumed state” commits around complex stop/resume windows.

**Dependencies and integration role**
- Strongly coupled to GDB subsystems:
  - target layer: `target_wait`, `target_resume`, `target_follow_fork`, `target_follow_exec`, thread options/events
  - breakpoint/watchpoint machinery: `bpstat_*`, `insert_breakpoints`, `delete_*breakpoints`, moribund breakpoint handling
  - inferior/thread models: `inferior`, `thread_info`, thread state transitions, pending wait statuses
  - architecture hooks: `gdbarch_*` for PC adjustment, single-step, displaced stepping, solib resolver skipping, longjmp support
  - symbols/solib/program space: `clone_program_space`, `try_open_exec_file`, `target_find_description`, `handle_solib_event`
  - UI/observers/interpreters: `interps_notify_*`, `gdb::observers::*`, terminal ownership, async event loop integration
- This file is effectively the coordinator between low-level target events and high-level debugger semantics.

**Risks and tricky areas**
- High global/stateful complexity:
  - many mutable globals and thread-local control flags interact across async and sync paths.
- Mode cross-product risk:
  - behavior differs across all-stop vs non-stop, target-non-stop vs UI non-stop, scheduler-locking variants, replay/record, and multi-inferior resumption.
- Fork/vfork correctness:
  - shared address spaces during `vfork` make breakpoint lifetime and detach sequencing fragile.
- Delayed/stale events:
  - pending waitstatus reuse, moribund breakpoints, `TARGET_WAITKIND_NO_RESUMED`, and PC adjustment heuristics exist to handle races.
- Target capability assumptions:
  - many branches depend on whether the target can identify SW/HW breakpoints, support thread options, async wait, displaced stepping, etc.
- Partial-file caution:
  - this chunk ends mid-`process_event_stop_test`; later stop-decision logic is not visible here.

**Study notes**
- Read this file as a state machine, not as linear control flow:
  - thread state (`THREAD_*`, `THREAD_INT_*`), pending waitstatus, and `control.*` fields are the real contract.
- Useful anchor paths for understanding:
  - `proceed` -> `resume_1` -> `do_target_resume`
  - `fetch_inferior_event`/`wait_for_inferior` -> `do_target_wait` -> `handle_inferior_event`
  - `handle_signal_stop` -> `process_event_stop_test`
- For binary-debugging semantics, pay special attention to:
  - `adjust_pc_after_break`
  - `follow_exec`
  - displaced stepping hooks and step-over queue management
  - vfork breakpoint suppression/restoration logic

### Chunk 2: `chunk-508c349b2dbf-00002-of-00002`

## `sources/binutils-gdb/gdb/infrun.c`

This chunk is the core of GDB’s mid/late inferior-run control for stepping, stop processing, signal policy, and inferior-call state preservation. It handles the “what do we do after a trap/step/stop?” decisions, especially around trampolines, inlined frames, reverse execution, multi-thread scheduling, and user-visible stop reporting.

- **Purpose**
  - Finishes step/next/stepi/nexti decisions after a stop: whether to stop now, continue stepping, skip a trampoline/prologue, or plant a temporary resume breakpoint.
  - Switches execution back to the thread that was previously stepping in all-stop mode.
  - Implements stop finalization and reporting (`normal_stop`, `print_*_reason`, `print_stop_event`).
  - Owns signal handling policy state (`handle`, `info signals`, pass/stop/print tables).
  - Preserves/restores inferior state for inferior function calls (`infcall_suspend_state`, `infcall_control_state`).
  - Registers the file’s commands, settings, observers, async event handler, and default signal policies in `INIT_GDB_FILE (infrun)`.

- **Important symbols and behavior**
  - Stepping/trampoline logic:
    - The opening block aggressively special-cases shared-library return trampolines, subroutine entry detection, reverse stepping through trampolines, undebuggable callees, inline-frame transitions, and “same line but non-statement” SALs.
    - `handle_step_into_function` steps to the post-prologue/start-of-real-code location, using `gdbarch_skip_prologue_noexcept`, `find_sal_for_pc`, and a temporary step-resume breakpoint.
    - `handle_step_into_function_backward` is the reverse-execution counterpart; it avoids step-resume breakpoints for epilogues and instead adjusts the step range.
    - `insert_step_resume_breakpoint_at_sal`, `_at_caller`, and high-priority variants encapsulate thread-local temporary breakpoint placement.
  - Thread resumption and all-stop coordination:
    - `switch_back_to_stepped_thread` and `restart_stepped_thread` decide whether another thread still needs to finish a step-over or step range before processing the current event.
    - `keep_going_stepped_thread` handles the tricky case where the originally stepping thread has already advanced, including planting a temporary single-step breakpoint to re-poll the correct event.
    - `should_step` centralizes whether a thread needs stepping semantics.
  - Exception/longjmp resumption:
    - `insert_longjmp_resume_breakpoint`, `insert_exception_resume_breakpoint`, `insert_exception_resume_from_probe`, and `check_exception_resume` translate unwinder/probe information into temporary resume breakpoints.
  - Resume/wait control:
    - `keep_going_pass_signal`, `keep_going`, `prepare_to_wait`, `stop_waiting`, and `end_stepping_range` are the core state-machine helpers for resuming the inferior and deciding whether infrun should wait for more events.
  - Stop reporting:
    - `normal_stop` is the main user-visible stop finalizer: updates thread lists, handles random-signal corner cases, maybe removes breakpoints, restores frame selection, runs `hook-stop`, and notifies observers.
    - `print_signal_exited_reason`, `print_exited_reason`, `print_signal_received_reason`, `print_no_history_reason`, `print_stop_location`, `print_stop_event` format stop causes and location output.
  - Signal policy:
    - `signal_stop_state`, `signal_print_state`, `signal_pass_state`, `signal_*_update`, `signal_catch_update`, `handle_command`, `info_signals_command`, `handle_completer`, and `gdb_signal_from_command` implement the CLI-visible signal policy tables.
    - `signal_cache_update` derives `signal_pass[]` from the underlying stop/print/pass/catch tables.
  - Siginfo convenience variable:
    - `siginfo_value_read`, `siginfo_value_write`, `siginfo_make_value`, `siginfo_funcs` implement lazy, architecture-dependent `$_siginfo` access via target object I/O.
  - Inferior-call preservation:
    - `infcall_suspend_state` snapshots thread suspend state, registers, and target siginfo; `restore` writes them back.
    - `infcall_control_state` snapshots GDB-side control state like `thread_control`, `inferior_control`, dummy-frame state, selected frame, and bpstat chain ownership.
  - Runtime configuration:
    - `execution_direction` plus `set_exec_direction_func` / `show_exec_direction_func` expose forward vs reverse execution.
    - `INIT_GDB_FILE (infrun)` registers settings including `non-stop`, `scheduler-locking`, `schedule-multiple`, `step-mode`, `displaced-stepping`, `exec-direction`, `detach-on-fork`, `disable-randomization`, `observer`, `stop-on-solib-events`, `follow-fork-mode`, `follow-exec-mode`, and the `handle` / `info signals` commands.

- **Dependencies visible in this chunk**
  - Architecture hooks: `gdbarch_*` for trampolines, prologue skipping, breakpoint address adjustment, signal info typing/reporting.
  - Frame and symbol machinery: `frame_info_ptr`, frame IDs/types, SAL lookup, block lookup, inline-frame helpers, symbol/value reading.
  - Breakpoint subsystem: momentary breakpoints, step-resume breakpoints, single-step breakpoints, breakpoint insertion/removal, bpstat.
  - Target/process/thread control: `process_stratum_target`, `target_waitstatus`, `resume`, `do_target_resume`, `target_read/write`, thread liveness, async capability, stop-all-threads behavior.
  - UI/observer/event-loop infrastructure: `ui_out`, annotations, async event handlers, observer hooks, command registration.
  - Regcache/internalvar support for state capture and `$_siginfo`.

- **Integration role**
  - This code is a central coordinator between low-level target stop events and the higher-level debugger UX. It translates raw traps/signals/steps into breakpoint management, thread scheduling choices, source-level stepping behavior, and printed stop reasons.
  - `INIT_GDB_FILE (infrun)` shows this file is also the registration point for much of GDB’s execution-control user interface.

- **Risks / edge cases**
  - Stepping behavior is highly branchy and architecture-sensitive; trampoline/prologue/address-adjustment mistakes can cause missed stops or infinite stepping loops.
  - Reverse execution paths are separate and not symmetric in all places, so regressions can easily become direction-specific.
  - All-stop vs non-stop behavior plus step-over queues and pending wait statuses create race-prone control flow.
  - `normal_stop` explicitly guards against inconsistent remote thread lists after signal stops, which suggests target integrations can invalidate assumptions about current-thread liveness.
  - Inferior-call save/restore spans target registers, siginfo, selected frame, and breakpoint state; partial restoration would be hard to debug.

- **Study notes**
  - Read this chunk as a state machine around `execution_control_state` and per-thread `control` fields: `step_range_*`, `trap_expected`, `step_resume_breakpoint`, `stop_step`, `stop_bpstat`.
  - The stepping logic is best understood by grouping cases: solib trampolines, normal subroutine calls, reverse stepping, inline frames, statement-boundary SAL handling.
  - `keep_going_pass_signal` is the key resume path; many helpers ultimately funnel into it after mutating thread/control state.
  - `save_infcall_suspend_state` vs `save_infcall_control_state` split “inferior program state” from “GDB control/session state”; that separation is important for understanding inferior function calls.
