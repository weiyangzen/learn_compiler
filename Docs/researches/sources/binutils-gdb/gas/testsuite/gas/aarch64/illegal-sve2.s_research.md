# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sve2.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/illegal-sve2.s`
Large negative SVE2/SME parser test: it enumerates invalid register classes, predicates, lane indices, immediates, `movprfx` combinations, memory forms, and malformed register lists. It depends on GAS’s AArch64 SVE2 operand validators and is a broad regression net, but maintenance is brittle because intent is encoded mostly by examples rather than per-case comments.
