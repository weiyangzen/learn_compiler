# Research: sources/binutils-gdb/sim/testsuite/or1k/mfspr.S

Source group: `group-000665-47126fe1148d`
Grouped report: `Docs/researches/groups/group-000665-47126fe1148d_research.md`

## `sources/binutils-gdb/sim/testsuite/or1k/mfspr.S`
- Purpose/config: validates `l.mfspr` and `l.mtspr` address calculation by targeting `SPR_MACLO` via different register/immediate decompositions. The comments explicitly distinguish correct address formation by addition versus a broken OR-based implementation.
- Key symbols/deps/integration/risks: `TEST_MFSPR` and `TEST_MTSPR` use `l.macrc`/`l.maci` to clear/set `MACLO` and then read/write through SPR instructions. This is a very targeted decoder/instruction-format regression with strong diagnostic value.
