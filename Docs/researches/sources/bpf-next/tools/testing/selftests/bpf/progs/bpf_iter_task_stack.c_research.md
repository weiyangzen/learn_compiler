# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_stack.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_task_stack.c`
Two `iter/task` programs around task stacks: one prints kernel stacks with `%pB`, the other verifies user-stack capture and seq-write bounds refinement using `bpf_get_task_stack()`. Role is stack helper coverage; major study point is verifier precision around returned stack length.
