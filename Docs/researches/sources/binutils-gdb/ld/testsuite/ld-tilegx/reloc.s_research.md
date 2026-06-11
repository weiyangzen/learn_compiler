# Research: sources/binutils-gdb/ld/testsuite/ld-tilegx/reloc.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tilegx/reloc.s`
Tile-Gx relocation corpus. `_start` uses jumps/branches to external functions, many immediate forms (`movei`, `moveli`, `shl16insli`, `mtspr`, `mfspr`, `mm`, `shli`), PC-relative expressions against `external1`/`external_data1`, and corresponding `.data` references. Integration is exhaustive relocation encoding validation across branch, immediate, multi-halfword constant synthesis, and data relocations. Risk/study: helper macros like `hw0/hw1_last/hw3_last` are the key symbolic relocation surface.
