# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-def-off.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/got-local-def-off.s`
VAX GOT/local-offset definition file with hidden and visible 3-byte objects `bar_hidden` and `bar_visible`. Purpose is to test address references with offsets against symbols of different visibilities. Integration is with `got-local-ref-off-*` consumers. Risk/study: visibility affects whether accesses can be treated as local.
