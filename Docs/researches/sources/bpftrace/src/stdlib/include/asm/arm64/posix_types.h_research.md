# Research: sources/bpftrace/src/stdlib/include/asm/arm64/posix_types.h

Source group: `group-004694-e4f87e418ee7`
Grouped report: `Docs/researches/groups/group-004694-e4f87e418ee7_research.md`

## `sources/bpftrace/src/stdlib/include/asm/arm64/posix_types.h`
Purpose: arm64 overrides old uid/gid typedefs and then includes generic POSIX kernel types. Important symbols/configuration: `__kernel_old_uid_t`, `__kernel_old_gid_t`. Dependencies: `asm-generic/posix_types.h`. Integration: preserves arm64’s expected legacy typedefs in the embedded header set. Risks/study notes: legacy typedef choices can affect binary compatibility of older structs/APIs.
