# Research: sources/binutils-gdb/gas/testsuite/gas/ia64/label.s

Source group: `group-000250-3bb2b6c20e2c`
Grouped report: `Docs/researches/groups/group-000250-3bb2b6c20e2c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ia64/label.s`
Tests label placement inside explicit IA-64 bundles: `label0` at slot 0, `label1` at slot 1, `label2` at slot 2, and `label3` after a full bundle. Integration is with bundle/slot address assignment and label resolution under `.explicit`. Risk is narrow but important for correct disassembly/symbol offsets.
