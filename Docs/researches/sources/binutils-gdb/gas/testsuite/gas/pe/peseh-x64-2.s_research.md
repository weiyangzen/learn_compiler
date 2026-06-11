# Research: sources/binutils-gdb/gas/testsuite/gas/pe/peseh-x64-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/peseh-x64-2.s`
Purpose: positive x64 SEH prologue test with stack probing. Symbols/config: `.seh_proc foo`, `.seh_pushreg`, `.seh_setframe`, `.seh_stackalloc`, call to `___chkstk`, external `bar`. Integration role: checks Windows x64 unwind metadata generation for standard framed functions with dynamic stack rounding. Risks/study: unwind directives must match instruction order exactly.
