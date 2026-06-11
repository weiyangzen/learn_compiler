# Research: sources/bpf-next/lib/kunit/try-catch.c

Source group: `group-003976-fbc963ef950f`
Grouped report: `Docs/researches/groups/group-003976-fbc963ef950f_research.md`

## `sources/bpf-next/lib/kunit/try-catch.c`
- Purpose: executes a potentially faulting/timing-out function in a helper kthread and invokes a catch handler on abnormal exit.
- Important symbols/configuration: `kunit_try_catch_throw()`, `kunit_generic_run_threadfn_adapter()`, `kunit_try_catch_run()`.
- Dependencies/integration: uses `kthread_create`, `wait_for_completion_timeout`, `kthread_stop`, `task_struct->vfork_done`, and KUnit logging.
- Risks/study notes: exit code mapping is subtle: thrown aborts use `-EFAULT`, initial thread state uses `-EINTR`, timeout becomes `-ETIMEDOUT`. A fresh kernel thread is created per run, so this is isolation-oriented rather than cheap.
