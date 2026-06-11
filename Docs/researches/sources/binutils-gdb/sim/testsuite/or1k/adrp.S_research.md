# Research: sources/binutils-gdb/sim/testsuite/or1k/adrp.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/adrp.S`
- Purpose/config: tests `l.adrp` against both symbols and immediates, with data deliberately placed at `.org 0x10000` to make page calculations visible. It reports the current PC and symbol address as references.
- Key symbols/deps/integration/risks: built on the standard OR1K environment plus direct `ha/lo` relocation usage. Good study file for page-relative address semantics; risk is that expected values are layout-sensitive and tied to assembler/linker placement.
