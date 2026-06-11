# Research: sources/binutils-gdb/sim/testsuite/m68hc11/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/m68hc11/testutils.inc`
- Purpose: M68HC11 harness macros using special debug instruction bytes for write/exit.
- Important symbols/configuration: `exit` emits raw bytes `0xcd 0x03`; `pass` uses fixed text addresses (`0x8000` for `_pass`, `0x8006` for `_fail`) because the simulator loads all sections at `.text` base.
- Dependencies/integration: all M68HC11 tests depend on its fixed layout assumptions.
- Risks: address stability is hard-coded; comments explicitly say non-text section addresses are ignored by the simulator, so layout-sensitive.
- Study notes: unusual among harnesses because it relies on exact section placement rather than relocatable symbol references.
