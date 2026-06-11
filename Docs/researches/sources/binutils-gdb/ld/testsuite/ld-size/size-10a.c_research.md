# Research: sources/binutils-gdb/ld/testsuite/ld-size/size-10a.c

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-size/size-10a.c`
Driver for TLS `@SIZE` plus runtime access. It expects `bar_size == 10` and that `get_bar` writes `20` into element `2`. Integration exercises both size relocation and working TLS storage. Risk/study: the dual check ensures linker metadata and runtime TLS access are both correct.
