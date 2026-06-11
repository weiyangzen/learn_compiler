# Research: sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-arch-2b.s

Source group: `group-000499-222dd1198ac6`
Grouped report: `Docs/researches/groups/group-000499-222dd1198ac6_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-arch-2b.s`
Purpose: deliberately old/pre-v4 attribute fixture with a Thumb `foo`. Risk: `Tag_CPU_arch=0` plus `.thumb_func` is intentionally provocative; role is to verify linker attribute merging/diagnostics rather than code execution realism.
