# Research: sources/bpftrace/src/stdlib/include/linux/kernel.h

Source group: `group-004696-7184563e4c65`
Grouped report: `Docs/researches/groups/group-004696-7184563e4c65_research.md`

## `sources/bpftrace/src/stdlib/include/linux/kernel.h`
- Purpose: minimal UAPI umbrella exposing core kernel-adjacent constants/types to userspace.
- Important symbols: none defined directly; re-exports `linux/sysinfo.h` and `linux/const.h`.
- Dependencies: included headers only.
- Integration role: convenience header for userspace code expecting a Linux-style `kernel.h` entry point.
- Risks/study notes: content is intentionally tiny here; any meaningful ABI comes from the transitively included headers.
