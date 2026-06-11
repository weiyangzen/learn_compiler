# Research: sources/binutils-gdb/ld/testsuite/ld-spu/ear.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-spu/ear.s`
SPU test for `_EAR_` symbols in TOC/overlay contexts. It defines old-style `_EAR_` symbols in `.toe`, new-style ones in `.data`, and one in a custom data subsection, all 16-byte aligned/mostly spaced. Integration role is linker recognition/processing of `_EAR_` naming conventions. Risk/study: comments show backward-compatibility with “old-style” versus “new-style” symbol forms.
