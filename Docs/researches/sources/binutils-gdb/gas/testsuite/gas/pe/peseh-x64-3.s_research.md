# Research: sources/binutils-gdb/gas/testsuite/gas/pe/peseh-x64-3.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/peseh-x64-3.s`
Purpose: positive SEH handler-data test for a CRT startup function. Symbols/config: `.seh_handler __C_specific_handler, @except`, `.seh_handlerdata`, `.rva` scope table tuple, calls to `__security_init_cookie` and `__tmainCRTStartup`. Integration role: validates emission of `.xdata`/scope records for exception regions. Risks/study: labels `.l_startw/.l_endw` delimit handler-covered range.
