# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/wdispcall.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/wdispcall.s`
SPARC branch/call displacement test using custom section `.wdispcall`. It defines local `bar`, aligns heavily, then in `foo` emits two `call bar` sequences, one after modifying `%o7`. Integration likely checks call relocation/stub logic across large alignment gaps and in special sections. Risk/study: the explicit `or %r1, %g0, %o7` between calls suggests sensitivity to link-time call sequence rewriting.
