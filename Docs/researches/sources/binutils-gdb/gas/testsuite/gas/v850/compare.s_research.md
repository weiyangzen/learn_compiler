# Research: sources/binutils-gdb/gas/testsuite/gas/v850/compare.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/compare.s`
Purpose: positive coverage for compare/test and condition-code materialization. Important symbols: global `compare`; includes `cmp` register/immediate forms, `tst`, and a broad `setf` condition list (`v/nv/c/.../gt`). Dependencies/integration: validates condition-name parsing and encoding for V850 compare-family instructions. Risks/study: strong mnemonic coverage, but no explicit relocation/range/error cases.
