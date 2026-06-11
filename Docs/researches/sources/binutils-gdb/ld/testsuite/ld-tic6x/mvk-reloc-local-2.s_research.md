# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-2.s`
Full second local immediate-relocation case, adding `mvkh f-0x100`. Purpose is to test high-half computation with an explicit negative addend. Integration is local-symbol arithmetic relocation correctness. Risk/study: this addend form is more interesting than the plain label references.
