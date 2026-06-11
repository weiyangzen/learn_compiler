# Research: sources/binutils-gdb/sim/testsuite/msp430/testutils.inc

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/msp430/testutils.inc`
- Purpose/config: MSP430 harness with startup, syscall wrappers, and ROM-vs-RAM-aware `pass`/`fail` output. `__pass/__fail` deliberately use `__romdatastart` because no startup copies `.data` from LMA to VMA.
- Key symbols/deps/integration/risks: `start`, `system_call`, `write`, `exit`, `pass`, `fail` are the main interface. The ROM/LMA comment is the key study note: many test assumptions depend on running without CRT/data relocation, so address handling is intentionally “cheated.”
