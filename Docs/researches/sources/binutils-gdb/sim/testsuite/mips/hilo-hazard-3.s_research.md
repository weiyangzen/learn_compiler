# Research: sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-3.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-3.s`
- Purpose: tests that inserting two nops between HI/LO-sensitive operations avoids hazards on r6/all architectures.
- Important symbols/configuration: target metadata uses `-mips32r6 -mips64r6 all`; expected output is `pass`.
- Dependencies/integration: same shared `hilo-hazard.inc` sequence with different assembler/architecture context.
- Risks: again opaque without the include body.
- Study notes: this file is about timing/hazard model, not arithmetic correctness.
