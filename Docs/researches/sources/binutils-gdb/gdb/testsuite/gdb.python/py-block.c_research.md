# Research: sources/binutils-gdb/gdb/testsuite/gdb.python/py-block.c

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.python/py-block.c`
Lexical-block and `gdb.Block` API target. `block_func` nests scopes with shadowed `i`/`f` names and a marked inner return; `no_locals_func`, `few_locals_func`, and `many_locals_func` exist specifically for `Block.__repr__()` tests. No dependencies. Study note: shadowing is deliberate to test block-local symbol lookup.
