# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/int-insns.s

Source group: `group-000214-430e37987d2a`
Grouped report: `Docs/researches/groups/group-000214-430e37987d2a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/int-insns.s`
Positive integer-instruction smoke test covering shifts, `extr`, condition-code aliases, literal loads, branches, `movz`, logical immediates, and label syntax. The `.if 0` block preserves known-invalid variants for reference, so the visible active code mainly guards basic parser/encoder behavior.
