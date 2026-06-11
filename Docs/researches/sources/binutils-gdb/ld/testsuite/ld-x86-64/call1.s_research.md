# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/call1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/call1.s`
Minimal x86-64 indirect-call GOT test. `_start` does `call *foo@GOTPCREL(%rip)` to function `foo`. Integration checks linker relaxation or preservation of GOT-indirect calls. Study note: unlike direct `call foo`, this explicitly tests function-pointer style PLT/GOT behavior.
