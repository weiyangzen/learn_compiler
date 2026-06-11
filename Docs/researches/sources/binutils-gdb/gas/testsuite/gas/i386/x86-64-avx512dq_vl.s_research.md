# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq_vl.s

Source group: `group-000245-726b5c83f032`
Grouped report: `Docs/researches/groups/group-000245-726b5c83f032_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq_vl.s`
- Purpose: AVX-512DQ plus AVX-512VL regression source for the reduced vector-length forms, concentrating on `xmm`/`ymm` encodings that differ from the full-width `zmm` file.
- Important symbols/config: same minimal scaffold (`.text`, `_start`, later `.intel_syntax noprefix`); uses `%xmm30/%ymm30`, `%k5/%k7`, memory broadcast forms like `{1to2}`, `{1to4}`, `{1to8}`, and immediate-controlled instructions.
- Coverage focus: width-specific conversions, broadcasts, extracts/inserts, `vpmullq`, range/reduce, logical ops, fp-class ops, and movemask conversions for VL encodings; includes GAS width-disambiguating mnemonics such as `vcvtqq2psx/psy`, `vcvtuqq2psx/psy`, and `vfpclass...x/y`.
- Boundary values again target compressed displacement rules, but scaled to VL element counts: e.g. `2032/2048`, `4064/4096`, `508/512`, and matching negative ranges.
- Dependencies/integration: depends on EVEX VL support in GAS and correct syntax normalization across AT&T and Intel forms; complements `x86-64-avx512dq.s` by proving shorter-lane encodings are not accidentally treated like `zmm`-only forms.
- Risks/study notes: coverage is dense but selective to VL-relevant instructions; study this file beside the full-width DQ file to see where lane count changes broadcast arity, disp8 scaling, and mnemonic aliases.
