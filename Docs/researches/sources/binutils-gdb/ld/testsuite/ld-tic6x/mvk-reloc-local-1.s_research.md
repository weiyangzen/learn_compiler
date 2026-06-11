# Research: sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-tic6x/mvk-reloc-local-1.s`
Full local-symbol immediate-relocation test with `mvk a`, `mvkl b`, and `mvkh c`. Purpose is verifying all split-immediate forms against local data symbols. Integration is straightforward local relocation encoding. Risk/study: `mvkh` on a local symbol tests upper-half calculation after final placement.
