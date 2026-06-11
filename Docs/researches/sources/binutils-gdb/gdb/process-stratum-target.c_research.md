# Research: sources/binutils-gdb/gdb/process-stratum-target.c

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/process-stratum-target.c`
- Purpose: default implementation for process-stratum targets, i.e. targets that manage live process execution.
- Core defaults: `thread_architecture` resolves through the owning inferior; `has_all_memory`, `has_memory`, `has_stack`, `has_registers` all require a selected inferior/thread; `has_execution` requires a live `pid`.
- Inferior lifecycle integration: `follow_exec` and `follow_fork` push process targets onto new inferiors and seed initial threads when execution migrates or forks.
- Event bookkeeping: `maybe_add_resumed_with_pending_wait_status`, `maybe_remove_resumed_with_pending_wait_status`, and `random_resumed_with_pending_wait_status` maintain and query an intrusive list of threads that are both resumed and already hold a pending waitstatus, optimizing hot-path event selection.
- Utility helpers: `find_thread` searches within the owning inferior; `all_non_exited_process_targets` deduplicates active process targets across inferiors; `switch_to_target_no_thread` switches program space/inferior context without choosing a thread.
- Dependencies: inferior/thread registries, target stack manipulation, waitstatus/thread internal state, intrusive thread lists, and debug logging via `infrun_debug_printf`.
- Risks/study notes: correctness relies on callers keeping the pending-wait-status list synchronized with thread state transitions. `random_resumed_with_pending_wait_status` uses `rand()`, so ordering is intentionally nondeterministic.
