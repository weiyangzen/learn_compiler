# Research: sources/binutils-gdb/gdb/x86-fbsd-nat.c

Source group: `group-000403-a0674f51b788`
Grouped report: `Docs/researches/groups/group-000403-a0674f51b788_research.md`

## `sources/binutils-gdb/gdb/x86-fbsd-nat.c`
- Purpose: FreeBSD-specific x86 nat extensions beyond generic BSD support.
- Important symbols: `low_new_fork` copies the parent debug-register mirror into the child because the kernel clears hardware break/watchpoints across `fork`; `probe_xsave_layout` queries `PT_GETXSTATE_INFO` once and derives `x86_xsave_layout`.
- Dependencies/integration: uses generic x86 debug-register mirror helpers and optional xstate layout code from `nat/x86-xstate.h`.
- Risks: fork handling assumes GDB core will later remove inherited break/watchpoints; if mirror state diverges from kernel state, cleanup behavior can be surprising.
- Study notes: this file mainly exists to reconcile FreeBSD kernel behavior with GDB core assumptions.
