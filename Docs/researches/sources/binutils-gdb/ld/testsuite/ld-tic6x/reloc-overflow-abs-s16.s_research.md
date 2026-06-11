# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-abs-s16.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/reloc-overflow-abs-s16.s`
Intentional overflow test for signed-16-bit absolute relocation via `mvk .S1 s,a1`. Purpose is to trigger or validate linker overflow diagnostics. Integration is negative testing. Study note: there is no definition of `s` here because the harness likely supplies an out-of-range value.
