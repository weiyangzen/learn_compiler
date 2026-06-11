# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/signal.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/signal.h`
Purpose: matching declarations/types for the freestanding signal shim. Important content is inclusion of `linux/signal.h`, `sighandler_t`, and prototypes for the wrapper functions. Integration role: glue between `test.c` and the raw-syscall implementations. Study note: it uses kernel UAPI types directly instead of libc signal headers.
