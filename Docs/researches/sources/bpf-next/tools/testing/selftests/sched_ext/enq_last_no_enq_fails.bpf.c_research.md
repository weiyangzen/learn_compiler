# Research: sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_last_no_enq_fails.bpf.c`
Purpose: negative configuration test for `SCX_OPS_ENQ_LAST` without an `ops.enqueue()` callback. Key symbols: `exit_kind` written in sleepable exit callback, `enq_last_no_enq_fails_ops.flags = SCX_OPS_ENQ_LAST`. Integration: the scheduler is expected to eject itself after attach. Study note: it tests validation of struct_ops contract rather than scheduling logic.
