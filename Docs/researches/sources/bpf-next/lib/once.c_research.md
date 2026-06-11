# Research: sources/bpf-next/lib/once.c

Source group: `group-003979-bdfc20a66040`
Grouped report: `Docs/researches/groups/group-003979-bdfc20a66040_research.md`

## `sources/bpf-next/lib/once.c`
Purpose: implementation support for `DO_ONCE()` and `DO_ONCE_SLEEPABLE()` style one-time execution with static-branch disabling after first completion.
Important symbols: `__do_once_start/__do_once_done` use `once_lock`; `__do_once_sleepable_start/__do_once_sleepable_done` use `once_mutex`; `once_disable_jump()` schedules deferred static-key disable via `once_deferred()` and holds a module reference while work runs.
Dependencies: static keys, workqueues, spinlocks/mutexes, module refcounting.
Integration role: low-level helper behind macros in `linux/once.h`, optimizing future calls away after the one-time action succeeds.
Risks: non-sleepable path defers `static_branch_disable()` because immediate patching may be unsafe in atomic context; the sleepable variant disables the branch synchronously and ignores its `mod` argument in the visible implementation.
Study notes: the sparse `__acquire/__release` annotations explain the odd early-return bookkeeping; the `done` flag is authoritative, the static key is just the fast-path eliminator.
