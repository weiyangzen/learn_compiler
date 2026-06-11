# Research: sources/binutils-gdb/gdb/process-stratum-target.h

Source group: `group-000338-7f2c8613acc5`
Grouped report: `Docs/researches/groups/group-000338-7f2c8613acc5_research.md`

## `sources/binutils-gdb/gdb/process-stratum-target.h`
- Purpose: declares the abstract base class for all process-stratum targets.
- Key API: fixes `stratum()` to `process_stratum`, provides overridable `connection_string`, async/non-stop/randomization capability defaults, per-thread architecture lookup, follow-exec/fork hooks, shareability contract, thread lookup, and pending-wait-status bookkeeping.
- Important state: public `threads_executing`, `connection_number`, and `commit_resumed_state`; private `m_resumed_with_pending_wait_status` intrusive list caches resumed threads with pending events.
- Behavioral contract: comments around `commit_resumed_state` define a batching model where targets may defer actual resumption until `commit_resumed`, and guarantee that `resume`, `stop`, and `wait` are called with the flag false.
- Helper APIs: `as_process_stratum_target` checked downcast, `all_non_exited_process_targets`, and `switch_to_target_no_thread`.
- Dependencies: `target_ops`, inferior/thread abstractions, checked static cast utilities, unordered sets, and thread list node types.
- Risks/study notes: subclasses inherit non-shareable behavior by default and must opt in explicitly. The correctness of the resumed-thread cache and `commit_resumed_state` protocol is central to process-target implementations layered on this base.
