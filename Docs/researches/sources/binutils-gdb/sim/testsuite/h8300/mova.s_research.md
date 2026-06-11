# Research: sources/binutils-gdb/sim/testsuite/h8300/mova.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/mova.s`
- Purpose/integration: very large `h8sx`-only address-generation test for `mova/*.*` forms, exercising byte/word/long scaling, 16/32-bit displacements, register and memory-based indexes, auto-inc/dec, nested addressing, and absolute forms.
- Important symbols/deps: `.data` symbol `foo` anchors many address calculations; expected results are pure addresses in `er1`/`er3`, so this file is more about effective-address computation than data movement.
- Risks/study notes: this is a dense encoding/EA oracle, with many comments showing raw opcodes and numbered subcases; several cases intentionally point “into the woods,” so only computed-address shape, not dereferenced data validity, is checked.
