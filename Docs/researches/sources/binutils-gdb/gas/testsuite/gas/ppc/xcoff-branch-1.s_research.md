# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-branch-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-branch-1.s`
Purpose: XCOFF branch/csect relocation matrix. Symbols/config: global csects `.foo/.bar/.frob`, local labels `foo1/foo2`, many `bl` targets with csect-relative addends. Integration role: validates branch relocation across PR csects, locals, and addended targets. Risks/study: useful for understanding XCOFF branch symbol resolution rules.
