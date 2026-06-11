# Research: sources/binutils-gdb/sim/testsuite/or1k/mac.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/mac.S`
- Purpose/config: very large OpenRISC MAC-unit regression covering `l.mac`, `l.maci`, `l.macrc`, and `l.msb` across positive/negative operand combinations and seeded accumulator states. It inspects both `SPR_MACHI` and `SPR_MACLO`.
- Key symbols/deps/integration/risks: local helpers `TEST_MAC`, `TEST_MACI`, `TEST_MACRC`, `TEST_MSB` set SPR state, execute, and report results. Integration role is MAC datapath/status validation; the main risk is sheer density and duplication, which makes maintenance/error-auditing harder even though coverage is broad.
