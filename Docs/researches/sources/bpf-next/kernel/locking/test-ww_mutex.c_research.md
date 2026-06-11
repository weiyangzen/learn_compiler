# Research: sources/bpf-next/kernel/locking/test-ww_mutex.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/locking/test-ww_mutex.c`
- Purpose: loadable selftest module for `ww_mutex` APIs, exercising both wound-wait (`ww_class`) and wait-die (`wd_class`) behavior via init-time tests and a sysfs retrigger hook.
- Important symbols: `DEFINE_WD_CLASS(wd_class)`, `DEFINE_WW_CLASS(ww_class)`, global workqueue `wq`, `run_tests_store()` sysfs entry, and test families `test_mutex()`, `test_aa()`, `test_abba()`, `test_cycle()`, `stress()`.
- Concurrency model: tests coordinate worker threads with `work_struct`, `completion`, and shared `ww_acquire_ctx`; `test_abba*` and `test_cycle*` explicitly induce deadlock patterns and verify `-EDEADLK` handling or recovery via `ww_mutex_lock_slow()`.
- Dependencies/integration: depends on core `ww_mutex` APIs, workqueues, kernel RNG, and `CONFIG_DEBUG_WW_MUTEX_SLOWPATH` for deadlock injection suppression through `ww_acquire_init_noinject`.
- Risks/study notes: `stress()` uses a non-obvious `for (n = 0; nthreads; n++)` countdown pattern; tests are sensitive to scheduler timing and use timeouts rather than strict determinism. Good entry point for understanding expected API contracts and return codes.
