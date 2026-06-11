# Research: sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.c`
Purpose: harness confirming attach succeeds but the scheduler immediately exits due to invalid configuration. Key checks: attached link must exist, `skel->bss->exit_kind` must become nonzero. Risks/study notes: the test distinguishes “attach-time rejection” from “accepted then ejected”.
