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
