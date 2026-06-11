# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-aux-off.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-aux-off.s`
Auxiliary VAX object defining `baz` as a 3-byte object. Purpose is to support GOT/local-offset tests that reference external object sizes/offsets. Integration is with `got-local-ref-off-*` tests. Study note: multi-byte size allows offset `+1` and `+2` references.
