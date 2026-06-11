# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-after-alignment.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-after-alignment.s`
Purpose: Stress test for multi-pass `la.pcrel` relaxation across large gaps and removed alignment NOPs. Important symbols/config: multiple `la.pcrel $t0, target`, `.p2align 10`, huge `.rept` fillers, comments with pre/post-relax addresses. Integration/risk/study: the file is almost entirely boundary engineering; study the comments because they define which instructions should relax in pass 0 vs pass 2 and which must stay expanded.
