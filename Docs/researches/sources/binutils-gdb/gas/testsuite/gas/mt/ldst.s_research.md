# Research: sources/binutils-gdb/gas/testsuite/gas/mt/ldst.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mt/ldst.s`
Purpose: positive load/store addressing-mode coverage for mt. Symbols/config: `ldw_data`, `ld_text`, `ldh_text`, various `ld/ldh/ldw/ldb` and memory forms including indexed `@[rX+rY]` and stores. Integration role: validates literal loading, large immediates, symbol addresses, indexed loads, and store syntax. Risks/study: mix of signed/unsigned immediates and alternate load-width mnemonics is the main thing to inspect.
