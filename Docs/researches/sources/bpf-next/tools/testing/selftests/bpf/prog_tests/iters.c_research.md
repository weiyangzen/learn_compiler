# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/iters.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/iters.c`
Purpose: broad coverage for iterator features: numeric iterators, testmod seq iterators, task/VMA/task-thread iterators, css-task, css tree traversal, and several generated suites. Important symbols are the subtests `subtest_num_iters()`, `subtest_task_vma_iters()`, `subtest_task_iters()`, `subtest_css_task_iters()`, `subtest_css_iters()`, plus many skeletons and `RUN_TESTS(...)` invocations. Dependencies: cgroup helpers, `/proc/self/maps`, pthreads, syscall triggers, optional kernel test module support, and multiple iterator skeletons. Risks/study notes: several subtests validate exact counts/order against live kernel state, so they are sensitive to environment but also serve as executable documentation for iterator semantics.
