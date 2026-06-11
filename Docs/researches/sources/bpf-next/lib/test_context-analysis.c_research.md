# Research: sources/bpf-next/lib/test_context-analysis.c

Source group: `group-003983-d85e51736f22`
Grouped report: `Docs/researches/groups/group-003983-d85e51736f22_research.md`

## `sources/bpf-next/lib/test_context-analysis.c`
- Purpose: compile-only coverage for Clang context/thread-safety analysis on common kernel locking/RCU helpers; it exists to prove annotations and guard macros do not trigger false positives.
- Important symbols: `test_common_helpers()`, `TEST_SPINLOCK_COMMON(...)`, `TEST_OP_RW/RO`, many `test_*` functions for `spinlock`, `rwlock`, `mutex`, `seqlock`, `rwsem`, `RCU`, `SRCU`, `local_lock`, `ww_mutex`, and per-cpu lock patterns. The guarded fields use annotations like `__guarded_by`, `__pt_guarded_by`, `__rcu_guarded`.
- Dependencies/config: relies on kernel lock APIs plus context-analysis-specific macros such as `guard(...)`, `scoped_cond_guard(...)`, `lockdep_assert_*`, `context_unsafe(...)`, `__must_hold_shared(...)`; no runtime behavior is expected.
- Integration role: regression suite for compiler/annotation infrastructure under `lib/`; macro expansion is the core mechanism, so changes to lock helper APIs or annotations should be reflected here.
- Risks/study notes: comments explicitly note false negatives around `__bitlock`; tests only validate compilation, not runtime locking correctness. Study the `TEST_SPINLOCK_COMMON` generator first since it defines most of the file’s structure.
