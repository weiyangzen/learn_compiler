# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd_vl.s

Source group: `group-000233-cbee5f22c734`
Grouped report: `Docs/researches/groups/group-000233-cbee5f22c734_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512cd_vl.s`
Purpose: positive coverage for 32-bit AVX512CD with AVX512VL enabled, extending CD instructions to `xmm` and `ymm` widths.

Important symbols/configuration: label `cd:` is reused. The instruction set mirrors `avx512cd.s`, but every operation is split across VL widths: `vpconflictd/q`, `vplzcntd/q`, `vpbroadcastmw2d`, and `vpbroadcastmb2q` on `%xmm`/`%ymm`. The test matrix again spans masking, zeroing, memory operands, broadcast forms, and width-specific disp8 limits like `2032/2048` for `xmm` and `4064/4096` for `ymm`.

Dependencies/integration role: depends on GAS feature-combination logic, since these encodings are only legal when CD and VL are both active. It complements the full-width CD test by ensuring the same parser/encoder paths work for reduced vector lengths and both syntax modes.

Risks/study notes: because this is effectively a width-scaled clone of the full-width CD test, maintenance risk is duplication rather than missing concepts. Useful study angle: compare how the same mnemonic changes legal broadcast counts and disp8 boundaries as vector width shrinks.
