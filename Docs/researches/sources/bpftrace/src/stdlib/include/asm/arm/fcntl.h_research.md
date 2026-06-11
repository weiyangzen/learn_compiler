# Research: sources/bpftrace/src/stdlib/include/asm/arm/fcntl.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm/fcntl.h`
Purpose: ARM-specific `fcntl` shim overriding a few `O_*` values before including the generic table. Important symbols/configuration: `O_DIRECTORY`, `O_NOFOLLOW`, `O_DIRECT`, `O_LARGEFILE`. Dependencies: `asm-generic/fcntl.h`. Integration: makes ARM’s open-flag constants visible while reusing generic structs and remaining constants. Risks/study notes: these overrides are precisely the sort of arch ABI differences that make vendored headers necessary.
