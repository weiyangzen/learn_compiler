# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/system.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/system.c`
Purpose: minimal process/system call wrappers for freestanding BTI tests. Important symbols are `exit()` and `write()`, both delegating to the local `syscall()` helper. Integration role: enough runtime support to print TAP output and terminate. Study note: `exit()` marks `unreachable()` after the syscall because there is no libc cleanup path.
