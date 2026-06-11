# Research: sources/binutils-gdb/sim/testsuite/h8300/cmpb.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/cmpb.s`
- Purpose/integration: exhaustive `cmp.b` simulator/assembler test covering reg-reg, immediate-reg, and on `h8sx` a large matrix of memory forms including indirect, pre/post inc/dec, displacement, indexed, and abs16/abs32; comments at top double as opcode-form inventory, and many `;;; .word/.long` lines pin expected encodings.
- Important symbols/deps: `.data` fixtures `byte_src`, `pre_byte`, `byte_dst`, `post_byte`; heavy reliance on `testutils.inc` macros like `set_grs_a5a5`, `set_ccr_zero`, `test_*`, `fail/pass`; CPU gating via `sim_cpu` and `h8sx` conditions.
- Risks/study notes: CCR validation is still incomplete in early blocks (`fixme test ccr`), several cases are marked `ambiguous`, and a few visible lines look typo-prone (`mov #byte_dst er0`, `mov #pre_byte er0`, etc.), so this file is both an ISA regression suite and a parser/encoding edge-case source worth reading alongside assembler diagnostics.
