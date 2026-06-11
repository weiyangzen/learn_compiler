# Research: sources/binutils-gdb/sim/testsuite/m32c/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/m32c/testutils.inc`
- Purpose: M32C pass/fail/exit/start macros using simulator trap I/O.
- Important symbols/configuration: writes trap function code to `0x400`; `pass`/`fail` push byte count on stack and then apply `add.w #-3, sp`, with a comment noting simulator-specific offset expectations.
- Dependencies/integration: shared by M32C tests; assumes a particular sim trap ABI and stack layout quirk.
- Risks: the `-3` stack adjustment is explicitly suspicious and simulator-specific; any ABI change could break all harness output.
- Study notes: good example of a harness encoding nonstandard simulator calling conventions directly into macros.
