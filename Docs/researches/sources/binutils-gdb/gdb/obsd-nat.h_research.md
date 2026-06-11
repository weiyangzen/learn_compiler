# Research: sources/binutils-gdb/gdb/obsd-nat.h

Source group: `group-000335-00fc19d11f52`
Grouped report: `Docs/researches/groups/group-000335-00fc19d11f52_research.md`

## `sources/binutils-gdb/gdb/obsd-nat.h`
Purpose: declares the OpenBSD native target subclass. Important symbols: `class obsd_nat_target` with overrides for thread discovery, wait/fork handling, and attach/startup hooks. Dependencies/integration: public type boundary between generic ptrace support and OpenBSD-specific implementation. Risks/study notes: all behavioral detail is in the `.c`; the override set shows the intended integration surface.
