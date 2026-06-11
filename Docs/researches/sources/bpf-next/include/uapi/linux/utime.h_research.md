# Research: sources/bpf-next/include/uapi/linux/utime.h

Source group: `group-003883-1abad3ffbfa3`
Grouped report: `Docs/researches/groups/group-003883-1abad3ffbfa3_research.md`

## `sources/bpf-next/include/uapi/linux/utime.h`
Purpose: legacy UAPI definition for file access/modify time updates.

- Important symbols: `struct utimbuf { __kernel_old_time_t actime; modtime; }`.
- Dependencies: `linux/types.h`, specifically the legacy `__kernel_old_time_t`.
- Integration role: used by classic `utime`-style interfaces where userspace passes two timestamps.
- Risks: this is an old ABI shape and carries old-time-type semantics; time width and Y2038 concerns are the main thing to remember.
- Study notes: very small header, but important as an example of legacy time UAPI still preserved for compatibility.
