# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy-asm.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/arm-pseudo-unwind-legacy-asm.S`
Same overall scenario as the previous file, but the CFI uses legacy DWARF register number `80` for `s16` instead of raw register name `d8`. It saves/restores only `s16` and returns its low 32-bit value in `r0` with `r1 = 0`. Integration role is backward-compatibility coverage for obsolete ARM VFP numbering in unwind info. Study note: the comment explicitly defines the compatibility angle.
