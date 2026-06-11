# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-copy.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-copy.s`
- Purpose: extensive positive/disassembly test for AdvSIMD copy/move lane operations.
- Important symbols/configuration: covers `dup`, `smov`, `umov`, `mov` aliases, `ins` from GPRs and vectors; includes raw `.inst` encodings to verify disassembly when ignored immediate bits are nonzero.
- Dependencies: operand parser, alias selection, lane-index validation, and disassembler pretty-printing.
- Integration role: regression coverage for both source-level assembly acceptance and disassembly normalization of architecturally ignored bits.
- Risks: mixes encoding and disassembly concerns in one file; alias expectations live outside this source.
- Study notes: comments call out ignored imm fields, which is the most ABI/tooling-relevant aspect here.
