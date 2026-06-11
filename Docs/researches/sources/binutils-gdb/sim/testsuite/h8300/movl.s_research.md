# Research: sources/binutils-gdb/sim/testsuite/h8300/movl.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/movl.s`
- Purpose/integration: `mov.l` analogue of `movb.s`, spanning immediate/register/memory and, on `h8sx`, memory-to-memory forms plus multiple immediate widths (`#3`, `#16`, `#32`) and broad addressing-mode coverage.
- Important symbols/deps: `.data` fixtures `long_dst_dec`, `long_src`, `long_dst`; extensive `;;; .word/.long` comments document expected opcodes for binary-tooling validation.
- Risks/study notes: this is one of the best files for longword encoding study, but like `movb.s` it has some dense special-case same-register tests and a few comparison patterns that depend on prior register seeding rather than local literals; failures may reflect auto-update semantics more than copy semantics.
