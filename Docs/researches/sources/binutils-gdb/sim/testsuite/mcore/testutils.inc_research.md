# Research: sources/binutils-gdb/sim/testsuite/mcore/testutils.inc

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mcore/testutils.inc`
- Purpose: MCore harness macros for pass/fail/exit/start.
- Important symbols/configuration: `pass`/`fail` use `trap 1` with function ID in `r1`, stdout in `r2`, string in `r3`, count in `r4`; `exit` emits raw bytes `0x00 0x50`.
- Dependencies/integration: common to MCore tests.
- Risks: mixes macro-generated `.data` into expansion sites like many other harnesses; raw-byte exit encoding is simulator-contract sensitive.
- Study notes: small, conventional harness aside from byte-encoded exit.
