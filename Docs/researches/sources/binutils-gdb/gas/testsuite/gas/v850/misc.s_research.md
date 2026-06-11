# Research: sources/binutils-gdb/gas/testsuite/gas/v850/misc.s

Source group: `group-000271-82d7ef63ab5c`
Grouped report: `Docs/researches/groups/group-000271-82d7ef63ab5c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/v850/misc.s`
Purpose: positive coverage for miscellaneous privileged/control instructions. Important symbols: global `misc`; includes `di/ei/halt/nop/reti/trap`, `ldsr r7,psw`, `stsr psw,r7`. Dependencies/integration: hits control register name resolution and trap immediate bounds. Risks/study: only two trap immediates shown (`0`, `31`); enough to show accepted range endpoints.
