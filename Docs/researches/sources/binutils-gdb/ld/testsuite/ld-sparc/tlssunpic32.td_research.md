# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.td

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlssunpic32.td`
Expectation file for `tlssunpic32.s`, checking linked `.tdata` contents after a shared PIC link. It confirms final TLS image ordering/contents rather than code motion. Study note: source list includes `tlspic.s` because hidden external TLS symbols come from there.
