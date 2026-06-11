# Research: sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-1.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-1.s`
- Purpose: verifies the simulator reports MFHI/MFLO hazard violations on older MIPS-family machines where HI/LO reuse is too close.
- Important symbols/configuration: `# output:` expects a hazard diagnostic and stopped-program message; `hilo` macro comes from `hilo-hazard.inc`.
- Dependencies/integration: depends on unseen `hilo-hazard.inc` and MIPS `testutils.inc`; machine list is the main configuration here.
- Risks: without the included macro body, exact instruction sequence is opaque from this prompt.
- Study notes: this is simulator-diagnostic testing, not just architectural result testing.
