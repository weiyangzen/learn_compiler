# Research: sources/bpftrace/src/stdlib/include/asm/arm64/fcntl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/fcntl.h`
Purpose: arm64 fcntl shim that overrides a few `O_*` values for compat support before including the generic definitions. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies: `asm-generic/fcntl.h`. Integration: ensures `<asm/fcntl.h>` resolves with arm64-specific flag values. Risks/study notes: these constants participate directly in syscall ABI, so copy drift matters.
