# Research: sources/binutils-gdb/config/bootstrap-debug.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-debug.mk`
Purpose: lightweight bootstrap mode checking that debug info generation does not affect object code.

Important symbols/configuration: `STAGE2_CFLAGS += -gtoggle`, `do-compare=compare-debug`. Dependencies: GCC `-gtoggle`, compare-debug script. Integration role: cheapest debug consistency bootstrap variant. Risks/study notes: less thorough than `bootstrap-debug-lean.mk`.
