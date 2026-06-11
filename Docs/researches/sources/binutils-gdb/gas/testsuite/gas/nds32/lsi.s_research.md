# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/lsi.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/lsi.s`
Purpose: immediate-offset load/store coverage. Symbols/config: `lwi/lhi/lhsi/lbi/lbsi` and stores, immediate shifts like `(1 << 2)` and negatives. Integration role: checks constant-expression folding inside address syntax and `.bi` writeback variants. Risks/study: signed byte/halfword immediates are deliberate edge cases.
