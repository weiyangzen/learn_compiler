# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/signal.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/signal.c`
Purpose: tiny libc replacement for signal-set and sigaction helpers in the freestanding BTI tests. Important symbols are `sigemptyset()`, `sigaddset()`, `sigaction()`, and `sigprocmask()`, all implemented via raw syscalls/constants. Integration role: lets the BTI binaries handle `SIGILL` without glibc. Study note: functionality is deliberately narrow and only covers what the local test driver needs.
