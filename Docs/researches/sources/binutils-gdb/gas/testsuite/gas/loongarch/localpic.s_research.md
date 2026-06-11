# Research: sources/binutils-gdb/gas/testsuite/gas/loongarch/localpic.s

Source group: `group-000253-45376d61edcb`
Grouped report: `Docs/researches/groups/group-000253-45376d61edcb_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/loongarch/localpic.s`
Purpose: GOT/PC-relative/absolute local PIC relocation test. Important symbols/config: `foo`, `.quad 0`, `%got_pc_hi20`, `%got_pc_lo12`, `%got64_*`, `%got_hi20`, `%got_lo12`, `.set sym,0xabba`. Dependencies/integration: validates local/global GOT access forms in both 32-bit-style and 64-bit-style sequences. Risks/study notes: the file is pure relocation-sequence coverage; `sym` being a `.set` constant is a useful edge.
