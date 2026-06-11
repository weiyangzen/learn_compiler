# Research: sources/binutils-gdb/sim/testsuite/h8300/mac.s

Source group: `group-000661-62557810a3f4`
Grouped report: `Docs/researches/groups/group-000661-62557810a3f4_research.md`

## `sources/binutils-gdb/sim/testsuite/h8300/mac.s`
- Purpose/integration: multiply-accumulate coverage for `clrmac`, `ldmac`, `stmac`, and `mac @er1+, @er2+` on `h8300s`/`h8sx`, including same-register source/destination and accumulation across an array.
- Important symbols/deps: data fixtures `src1`, `src2`, and `array`; accumulator halves are read via `stmac mach/macl`; tests check both arithmetic result and CCR state after accumulator reads.
- Risks/study notes: strong semantic coverage of MAC state, including sign extension and >32-bit accumulation; because MAC state persists, `clrmac` is a critical integration prerequisite for later blocks.
