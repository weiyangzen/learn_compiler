# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/system.h

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/system.h`
Purpose: minimal runtime header for the BTI freestanding environment. Important symbols are typedefs for `size_t`/`ssize_t`, includes of kernel/compiler/arm64 UAPI headers, and prototypes for `syscall`, `exit`, and `write`. Integration role: shared ABI surface for all BTI C sources. Study note: it relies entirely on kernel headers, not libc headers.
