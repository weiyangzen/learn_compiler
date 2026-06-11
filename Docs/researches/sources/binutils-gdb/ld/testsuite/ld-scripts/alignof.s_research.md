# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/alignof.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/alignof.s`
Purpose: tests linker-script handling of input section alignment. `.text` is `.p2align 6`, `.data` is `.p2align 4`, each containing one word. Integration role: provides known input alignments for `ALIGNOF`/placement checks. Risk: section alignment, not data, is the signal.
