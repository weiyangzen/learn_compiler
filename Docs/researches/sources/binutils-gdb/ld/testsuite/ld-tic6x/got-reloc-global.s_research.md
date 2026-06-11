# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/got-reloc-global.s`
Baseline C6x global GOT relocation test. It loads DSBT base into `B14`, then accesses `$GOT(a)` for global object `a` in `.neardata`. Integration is standard GOT relocation emission under DSBT. Study note: `.note.GNU-stack` marks the object as non-exec-stack cleanly.
