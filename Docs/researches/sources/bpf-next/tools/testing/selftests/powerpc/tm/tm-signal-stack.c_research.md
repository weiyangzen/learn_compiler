# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-stack.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-signal-stack.c`
Purpose: crash-resistance test for signal delivery in a transaction with a bogus stack pointer. The child sets `r1 = 0`, begins and suspends a transaction, then dereferences NULL to trigger SIGSEGV after registering a handler. Integration role: ensures kernel signal-delivery reclaim paths do not double-treclaim or otherwise crash when the user stack is invalid. Risks/study notes: success is basically “child exits somehow and machine did not crash”; there is no meaningful in-process recovery path.
