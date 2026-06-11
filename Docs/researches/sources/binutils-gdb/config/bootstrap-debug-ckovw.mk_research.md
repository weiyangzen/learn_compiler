# Research: sources/binutils-gdb/config/bootstrap-debug-ckovw.mk

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/bootstrap-debug-ckovw.mk`
Purpose: enforce presence of `-fcompare-debug` across host and target builds in full bootstrap testing.

Important symbols/configuration: `FORCE_COMPARE_DEBUG`, `POSTSTAGE1_HOST_EXPORTS`, `BASE_TARGET_EXPORTS`; comments show optional warning-based variants. Dependencies: environment propagation through make exports. Integration role: supplemental guard used with other debug bootstrap configs. Risks/study notes: mostly policy/export plumbing rather than compilation flags itself.
