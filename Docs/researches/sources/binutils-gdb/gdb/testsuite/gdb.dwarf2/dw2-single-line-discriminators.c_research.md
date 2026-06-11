# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-single-line-discriminators.c

Source group: `group-000384-d99773ddcb83`
Grouped report: `Docs/researches/groups/group-000384-d99773ddcb83_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-single-line-discriminators.c`
- Purpose: source form of the discriminator testcase.
- Important symbols/configuration: global `int x`; `main` initializes `x`, then runs `for (i = 0; i < 10; ++i) continue;`.
- Dependencies/integration: used to derive or explain the companion assembly with discriminators.
- Risks/study notes: all substantive debugger behavior comes from line metadata on the single loop line.
