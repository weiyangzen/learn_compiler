## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq.s`
- Purpose: exhaustive GAS x86-64 assembly corpus for AVX-512DQ full-width EVEX forms, covering both AT&T syntax and ` .intel_syntax noprefix` spellings in one file.
- Important symbols/config: only `.text` and `_start`; uses `%zmm/%ymm/%xmm`, `%k5/%k7`, GPRs, masking `{%k7}`, zeroing `{z}`, broadcast decorators `{1to8}/{1to16}`, SAE/rounding controls, and immediate operands.
- Coverage focus: broadcast, convert, extract/insert, fp-class tests, range/reduce ops, mask-register ALU/moves, `vpmullq`, logical ops, and movemask conversions; many lines pair register, memory, broadcast-memory, and immediate variants.
- Boundary testing is a major theme: displacements such as `4064/4096`, `8128/8192`, `-4096/-4128`, `-8192/-8256`, etc. explicitly probe EVEX compressed-disp8 cutoff behavior.
- Dependencies/integration: depends on GAS EVEX parsing/encoding, x86-64 register naming, and dual-syntax support; acts as a regression input in `gas/testsuite/gas/i386` rather than runnable program logic.
- Risks/study notes: this is encoding-surface coverage, not semantic validation; the huge manual matrix is brittle and easy to leave incomplete, but it is useful as a map of which AVX-512DQ forms need mask, broadcast, disp8, and syntax-mode coverage.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512dq_vl.s`
- Purpose: AVX-512DQ plus AVX-512VL regression source for the reduced vector-length forms, concentrating on `xmm`/`ymm` encodings that differ from the full-width `zmm` file.
- Important symbols/config: same minimal scaffold (`.text`, `_start`, later `.intel_syntax noprefix`); uses `%xmm30/%ymm30`, `%k5/%k7`, memory broadcast forms like `{1to2}`, `{1to4}`, `{1to8}`, and immediate-controlled instructions.
- Coverage focus: width-specific conversions, broadcasts, extracts/inserts, `vpmullq`, range/reduce, logical ops, fp-class ops, and movemask conversions for VL encodings; includes GAS width-disambiguating mnemonics such as `vcvtqq2psx/psy`, `vcvtuqq2psx/psy`, and `vfpclass...x/y`.
- Boundary values again target compressed displacement rules, but scaled to VL element counts: e.g. `2032/2048`, `4064/4096`, `508/512`, and matching negative ranges.
- Dependencies/integration: depends on EVEX VL support in GAS and correct syntax normalization across AT&T and Intel forms; complements `x86-64-avx512dq.s` by proving shorter-lane encodings are not accidentally treated like `zmm`-only forms.
- Risks/study notes: coverage is dense but selective to VL-relevant instructions; study this file beside the full-width DQ file to see where lane count changes broadcast arity, disp8 scaling, and mnemonic aliases.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512er-rcig.s`
- Purpose: narrow test for AVX-512ER instructions that accept `{sae}` in RCIG-specific forms, with no memory or masking matrix.
- Important symbols/config: `.text`, `_start`, and an Intel-syntax half; only ten instructions are exercised: `vexp2*`, `vrcp28*`, and `vrsqrt28*` across vector and scalar widths.
- Coverage focus: syntax placement of `{sae}` in both AT&T and Intel spellings, especially scalar 3-operand forms like `vrcp28ss`/`vrsqrt28sd`.
- Dependencies/integration: depends on GAS recognizing SAE on AVX-512ER encodings and emitting the same instruction family in both syntax modes.
- Risks/study notes: intentionally shallow; it checks RCIG/SAE acceptance only, not displacement, masking, broadcast, or boundary encoding behavior. Use it as the minimal syntax reference before reading the larger ER file.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512er.s`
- Purpose: broader AVX-512ER source corpus covering vector and scalar ER instructions with memory, masking, broadcast, disp8 thresholds, and SAE forms in both syntaxes.
- Important symbols/config: `.text`, `_start`, then Intel syntax; uses `%zmm29/%zmm30`, `%xmm28/%xmm29/%xmm30`, `%k7`, memory broadcasts `{1to16}` and `{1to8}`, and scalar masked destinations.
- Coverage focus: `vexp2ps/pd`, `vrcp28ps/pd/ss/sd`, and `vrsqrt28ps/pd/ss/sd`; vector forms test plain register, `{sae}`, memory, and broadcast-memory operands, while scalar forms test masked destinations and SAE with register or memory third operands.
- Boundary testing mirrors EVEX disp8 compression thresholds with positive and negative edge pairs like `8128/8192`, `508/512`, `1016/1024`.
- Dependencies/integration: depends on GAS EVEX encoding for AVX-512ER and syntax translation between AT&T and Intel notations; serves as the main ER regression body, with the RCIG file isolating the SAE-only subset.
- Risks/study notes: the file validates accepted encodings, not hardware behavior; scalar masked-only patterns are worth noting because they differ structurally from the simpler vector lines.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-nondef.s`
- Purpose: targeted objdump/GAS regression for EVEX encodings whose bit fields are intentionally non-default, using `.insn` to force forms normal mnemonics would not express or would reject.
- Important symbols/config: no `_start`; uses raw `.insn EVEX...` directives alongside mnemonic lines and comments describing the intended EVEX state, including null vs non-null RC, EVEX `{B,R'}` combinations, and illegal broadcast-bit scenarios.
- Coverage focus: `vrndscalesd`, `vpminud`, and `vpmovdb`; the mnemonic lines establish the “normal” forms, while `.insn` injects altered encodings for disassembly verification.
- Dependencies/integration: depends on GAS raw EVEX assembler support and on downstream disassembly honoring these non-default bits instead of canonicalizing them away.
- Risks/study notes: commented-out lines show negative cases but do not themselves assert rejection here; this file is about binary-tooling visibility of unusual encodings, not instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-opts.s`
- Purpose: option/alias test for AVX-512F move-family mnemonics with and without the `.s` suffix.
- Important symbols/config: `.text`, `_start`, then Intel syntax; every `.s`-suffixed mnemonic is paired immediately with its unsuffixed equivalent for the same operands.
- Coverage focus: move instructions only: `vmovapd/aps`, `vmovd`, `vmovdqa32/64`, `vmovdqu32/64`, `vmovq`, `vmovsd`, `vmovss`, `vmovupd`, `vmovups`, including masked and zeroing EVEX forms where applicable.
- Dependencies/integration: depends on GAS accepting `.s` as a synonym or spelling variant without changing encoding, across both AT&T and Intel syntaxes.
- Risks/study notes: very narrow functional scope, but high regression value because assembler mnemonic-option handling can drift independently of EVEX encoding logic; read it as a normalization test, not an instruction coverage test.

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512f-rcig.s`
- Purpose: very large RCIG/SAE-focused AVX-512F regression corpus, validating which EVEX instructions accept `{sae}` and how GAS spells them in both syntaxes.
- Important symbols/config: `.text`, `_start`, then Intel syntax; heavy use of `%k5` mask outputs, scalar/vector FP compare aliases, immediate predicates, integer-conversion destinations in GPRs, and many `{sae}` placements.
- Coverage focus: compare families (`vcmpeq*`, `vcmp*` aliases, `vcmppd/ps/sd/ss`), `vcomi/ucomi`, conversions (`vcvt*`), exponent/mantissa ops (`vgetexp*`, `vgetmant*`), min/max, fixup, and round-scale instructions. Immediate-controlled variants are tested with both hex and decimal immediates.
- This file is mostly register-register syntax coverage, not memory/disp8 coverage; it verifies SAE attachment points and alias tables more than addressing behavior.
- Dependencies/integration: depends on GAS EVEX parser, AVX-512F alias resolution, and correct Intel-vs-AT&T operand order for mask outputs and immediates.
- Risks/study notes: because the compare aliases are manually enumerated, alias-table drift is a real maintenance risk; this file is a good reference for every SAE-capable AVX-512F mnemonic spelling visible to the assembler.
