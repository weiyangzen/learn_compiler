# Research: sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-breakpoint.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.guile/scm-breakpoint.c`
Breakpoint/probe exercise containing `multiply`, `add`, looped updates to global `result`, and optional SDT probe `DTRACE_PROBE1` behind `USE_PROBES`. It integrates as a target for Guile breakpoint APIs, with dependencies on SystemTap headers when probes are enabled; the loop gives repeated hit opportunities.
