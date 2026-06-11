# Research: sources/binutils-gdb/gas/testsuite/gas/arm/movw-local.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/movw-local.s`
Purpose: local symbol `movw/movt` relocation test in ARM and Thumb. Important symbols/config: `#:lower16: bar`, `#:upper16: bar`, large `.space`. Dependencies: MOVW/MOVT relocation emission across states. Integration role: ABI/tooling-relevant immediate-split relocation regression. Risks/study: straightforward.
