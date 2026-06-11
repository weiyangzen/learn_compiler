# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-invalid.s

Source group: `group-000215-309a9f2ac01e`
Grouped report: `Docs/researches/groups/group-000215-309a9f2ac01e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme-tmop-invalid.s`
Negative tests for TMOP operand typing and index bounds: wrong tuple element widths, wrong mnemonic/width pairings (`stmopa`, `utmopa`, `bftmopa`), and out-of-range lane indices like `z20[4]`. It is tightly coupled to the valid TMOP files as the rejection counterpart. Study note: this file shows the minimal set of invalid axes the parser is expected to diagnose.
