# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null_fail.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/raw_tp_null_fail.c`
Purpose: negative nullability tests for raw tracepoint args. Two programs intentionally dereference maybe-null trusted pointers from a module tracepoint arg and from `sched_pi_setprio`, with expected verifier messages. Integration role is to pin down `trusted_ptr_or_null_` enforcement.
