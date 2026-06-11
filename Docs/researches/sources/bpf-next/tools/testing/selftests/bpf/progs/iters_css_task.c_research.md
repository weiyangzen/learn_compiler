# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css_task.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_css_task.c`
Purpose: tests `css_task` iteration across LSM, `iter/cgroup`, and sleepable tracing contexts. Key pieces are `bpf_cgroup_from_id/release`, `CSS_TASK_ITER_PROCS`, `iter_css_task_for_each` counting target tasks in a cgroup, `cgroup_id_printer` emitting seq output with prologue/epilogue, and `iter_css_task_for_each_sleep` as a sleepable smoke test. Integration role: shows both seq-iterator style and hook-triggered counting on the same iterator primitive.
