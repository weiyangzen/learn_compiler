# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/child.h

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/child.h`
Purpose: shared parent/child synchronization helpers built on process-shared semaphores. Important symbols/config: `struct child_sync`, failure macros `CHILD_FAIL_IF`, `PARENT_FAIL_IF`, `PARENT_SKIP_IF_UNSUPPORTED`, and functions `init_child_sync()/wait_*()/prod_*()`. Integration role: common coordination layer for pkey/core-pkey ptrace tests. Risks/study notes: functions are defined directly in the header and are not `static`, so they are safe only because each test is built as a separate binary.
