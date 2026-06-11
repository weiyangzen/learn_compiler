# Research: sources/binutils-gdb/gas/testsuite/gas/vax/broken_word.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/vax/broken_word.s`
Purpose: tests VAX `.word` case-table fixups where branch/jump synthesis is needed for out-of-range case offsets. Important symbols: function `asmfn`, table labels `.casetable`/`.casetableend`, cases `case1/2/3`, and large `.skip` gaps to force one case out of signed-word reach. Dependencies/integration: tied directly to GAS “broken word” relaxation logic for switch tables and VAX disassembly expectations. Risks/study: this is a key consumer of the generic `rs_broken_word` machinery visible later in `write.c`.
