# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbin.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsbin.s`
Purpose: extensive executable-side TLS optimization corpus covering IE, IE->LE, direct `%fs` access, hidden/local/global TLS, and large-model immediates for many symbols in `.tbss`. Integration role is a dense relocation/relaxation testbed for x86-64 TLS linker optimizations. Study note: comments document intended model transitions; there is almost no runtime meaning beyond exercising relocations.
