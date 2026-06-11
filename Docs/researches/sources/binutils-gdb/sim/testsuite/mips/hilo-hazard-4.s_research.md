# Research: sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-4.s

Source group: `group-000663-c1fb5c617413`
Grouped report: `Docs/researches/groups/group-000663-c1fb5c617413_research.md`

## `sources/binutils-gdb/sim/testsuite/mips/hilo-hazard-4.s`
- Purpose: microMIPS version of the HI/LO hazard-spacing test, expecting success.
- Important symbols/configuration: assembles with `-mmicromips`; includes local copyright block because it is a contributed specialized testcase.
- Dependencies/integration: shares the same `hilo` macro and harness pattern as the other hazard files.
- Risks: microMIPS encoding differences make this a distinct decoder-path test even if semantics match `-3`.
- Study notes: useful to remember that hazard behavior is tested across ISA encodings, not only classic MIPS mode.
