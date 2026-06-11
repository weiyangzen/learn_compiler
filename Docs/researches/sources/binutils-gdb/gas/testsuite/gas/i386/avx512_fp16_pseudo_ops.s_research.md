# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16_pseudo_ops.s

Source group: `group-000230-431e5bc5a1f5`
Grouped report: `Docs/researches/groups/group-000230-431e5bc5a1f5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_fp16_pseudo_ops.s`
- Purpose: focused tests for AVX512-FP16 compare pseudo-ops, especially `VCM*PH` and `VCM*SH` mnemonic aliases that stand in for compare-immediate forms.
- Important symbols/configuration: `.text`, `_start`, and later `.intel_syntax noprefix`. There is no control flow; the file is a flat catalogue of accepted compare spellings.
- What is being tested:
  - Pseudo-op families for packed half precision (`...ph`) and scalar half precision (`...sh`).
  - Predicate-name aliases such as `eq`, `lt`, `le`, `unord`, `neq`, `nlt`, `nle`, `ord`, `nge`, `ngt`, `false`, `ge`, `gt`, `true`, with ordered/unordered qualifiers like `_oq`, `_os`, `_uq`, `_us`, `_q`, `_s`.
  - Both the “named suffix” forms (`vcmpeq_oqph`) and shorter aliases (`vcmpeqph`) appear, so the assembler’s alias table is being stress-tested.
- Operand/configuration coverage:
  - Masked result forms via `%k5`/`%k5{%k7}` and Intel `k5{k7}`.
  - SAE-enabled register forms.
  - Register, plain memory, and broadcast memory inputs (`{1to32}` for packed forms).
  - Displacement boundary probing around EVEX compressed-disp limits: `8128/8192`, `-8192/-8256`, `1016/1024`, `-1024/-1032` for packed cases; `1016/1024` and negatives for scalar cases.
  - Both AT&T and Intel syntaxes are covered, again checking parser parity.
- Dependencies/integration role: this is a parser/alias-resolution regression test for GAS i386 AVX512-FP16 support. It relies on compare-predicate pseudo-op expansion, SAE validation, mask syntax handling, broadcast syntax, and disp8 boundary logic.
- Risks:
  - Because the file is alias-heavy and repetitive, it is easy for one predicate mapping or syntax flavor to go stale without obvious local signal.
  - Visible coverage is positive-only; invalid alias spellings or illegal modifier combinations are not exercised here.
  - The real semantic check is external: this file alone shows which source forms should assemble, not how they are expected to encode.
- Study notes:
  - Read this as a predicate-alias matrix, not algorithmic code.
  - If researching assembler internals, the key follow-up is the mapping from these pseudo-op names to the underlying compare immediate values used by `vcmpph`/`vcmpsh`.
