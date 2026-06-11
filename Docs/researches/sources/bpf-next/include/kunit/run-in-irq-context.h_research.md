# Research: sources/bpf-next/include/kunit/run-in-irq-context.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/kunit/run-in-irq-context.h`
- Purpose: helper to repeatedly execute a boolean test function concurrently in task, hardirq, and softirq contexts and report failures through KUnit expectations.
- Important symbols/configuration: `struct kunit_irq_test_state` tracks failure flags, per-context call counters, timer/work objects, and adaptive `interval`; `kunit_irq_test_timer_func()` runs in hardirq via `hrtimer`; `kunit_irq_test_bh_work_func()` runs on `system_bh_wq`; `kunit_run_irq_test()` drives the task-context loop for up to `max_iterations` or one second.
- Dependencies/integration: uses hrtimers, workqueues, atomics, `jiffies`, IRQ-context predicates (`in_hardirq()`, `in_serving_softirq()`), and KUnit assertion macros from `kunit/test.h`.
- Risks: the tested `func` must be safe in all three contexts and under concurrency; execution count is best-effort because the loop may stop on timeout after one second; timer interval auto-expands on slow systems, which can hide timing assumptions in the code under test.
- Study notes: this is explicitly aimed at exercising fallback paths that only appear when FPU/vector state is unavailable or already in use in kernel mode.
