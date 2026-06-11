# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_failure.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_task_failure.c`
Purpose: negative tests for task/CSS iterator preconditions. It asserts failures for iterating without RCU, unlocking and relocking inside the loop body, using CSS iteration without RCU, and calling `css_task` from an unsupported program type. Integration role: this file is the contract boundary for iterator context requirements.
