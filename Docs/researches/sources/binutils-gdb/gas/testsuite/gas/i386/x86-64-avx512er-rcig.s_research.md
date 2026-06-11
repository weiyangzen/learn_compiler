# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512er-rcig.s

Source group: `group-000245-726b5c83f032`
Grouped report: `Docs/researches/groups/group-000245-726b5c83f032_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512er-rcig.s`
- Purpose: narrow test for AVX-512ER instructions that accept `{sae}` in RCIG-specific forms, with no memory or masking matrix.
- Important symbols/config: `.text`, `_start`, and an Intel-syntax half; only ten instructions are exercised: `vexp2*`, `vrcp28*`, and `vrsqrt28*` across vector and scalar widths.
- Coverage focus: syntax placement of `{sae}` in both AT&T and Intel spellings, especially scalar 3-operand forms like `vrcp28ss`/`vrsqrt28sd`.
- Dependencies/integration: depends on GAS recognizing SAE on AVX-512ER encodings and emitting the same instruction family in both syntax modes.
- Risks/study notes: intentionally shallow; it checks RCIG/SAE acceptance only, not displacement, masking, broadcast, or boundary encoding behavior. Use it as the minimal syntax reference before reading the larger ER file.
