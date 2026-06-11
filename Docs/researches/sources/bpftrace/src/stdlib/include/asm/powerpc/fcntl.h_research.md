# Research: sources/bpftrace/src/stdlib/include/asm/powerpc/fcntl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/powerpc/fcntl.h`
Purpose: PowerPC `fcntl` shim overriding several `O_*` flags before using the generic definitions. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_LARGEFILE`, `O_DIRECT`. Dependencies: `asm-generic/fcntl.h`. Integration: provides PowerPC-specific flag values with generic structs/constants layered underneath. Risks/study notes: copied flag values must stay aligned with the target ABI.
