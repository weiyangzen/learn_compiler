# Research: sources/binutils-gdb/gdb/netbsd-tdep.h

Source group: `group-000334-ff4997df12fa`
Grouped report: `Docs/researches/groups/group-000334-ff4997df12fa_research.md`

## `sources/binutils-gdb/gdb/netbsd-tdep.h`
Purpose: declarations for NetBSD common target-dependent helpers. Important symbols: `nbsd_pc_in_sigtramp`, `nbsd_init_abi`, and the `info proc mappings` formatting helpers. Integration: lightweight shared header for NetBSD ABI/native code. Risk/study note: formatting helpers assume callers already extracted `kinfo_vmentry` fields correctly.
