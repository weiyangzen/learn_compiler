# Research: sources/binutils-gdb/config/bootstrap-debug-lean.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-debug-lean.mk`
Purpose: compare compiler internal state during stage3 with `-fcompare-debug`, favoring correctness checks over speed.

Important symbols/configuration: `STAGE2_CFLAGS += -fcompare-debug=`, `STAGE3_CFLAGS += -fcompare-debug`, `do-compare=compare-debug`. Dependencies: compare-debug script, GCC support for compare-debug. Integration role: more thorough bootstrap debug consistency test than plain `-gtoggle`. Risks/study notes: slower because it triggers extra dumps/recompilation.
