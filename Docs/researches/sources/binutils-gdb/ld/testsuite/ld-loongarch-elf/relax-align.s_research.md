# Research: sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align.s

Source group: `group-000501-667a7af6d229`
Grouped report: `Docs/researches/groups/group-000501-667a7af6d229_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-loongarch-elf/relax-align.s`
Purpose: Basic alignment-relaxation test around `la.local`. Important symbols/config: label `L1`, repeated `la.local $a0, L1`, `.align 3` with different max-skip arguments. Integration/risk/study: comments describe expected deletion of synthesized `andi` NOPs and final 16-byte alignment of the last `pcaddi`.
