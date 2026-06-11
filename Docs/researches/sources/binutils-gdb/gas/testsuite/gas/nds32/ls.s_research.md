# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/ls.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/ls.s`
Purpose: register-indexed load/store addressing coverage. Symbols/config: word/half/byte loads and stores, scaled index syntax `[$r1 + ($r2 << 1)]`, post-index `.bi` forms. Integration role: validates parser handling of scaled register offsets and writeback syntax. Risks/study: compare normal bracketed addressing versus `.bi` post-increment grammar.
