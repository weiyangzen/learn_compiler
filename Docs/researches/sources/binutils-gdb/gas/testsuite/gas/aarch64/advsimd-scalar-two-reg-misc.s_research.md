# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-two-reg-misc.s

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/advsimd-scalar-two-reg-misc.s`
- Purpose: positive test for scalar two-register miscellaneous AdvSIMD ops.
- Important symbols/configuration: covers `suqadd`, `sqabs`, zero-comparisons (`cmgt/cmeq/cmlt/cmge/cmle` with `#0`), `abs`, `sqxtn`, `usqadd`, `sqneg`, `neg`, `sqxtun`, `uqxtn`, `fcvtxn`.
- Dependencies: scalar unary op parser, compare-with-zero aliases, and narrowing conversions.
- Integration role: complements the scalar three-same and shift tests with unary/misc forms.
- Risks: no comments on architectural feature gating for `fcvtxn`; harness must supply the right target mode if needed.
- Study notes: this file mixes integer saturation/narrowing and FP conversion miscellany, so reading by opcode family is clearer than top-to-bottom.
