# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s/chunk-16c5adf111d6-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s/chunk-16c5adf111d6-00002-of-00003_research.md` |
| 3 | 524288-680541 | `Docs/researches/chunks/sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s/chunk-16c5adf111d6-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-16c5adf111d6-00001-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s`

- **Purpose:** GAS i386 testsuite input covering 32-bit AT&T-syntax encodings for AVX-512F plus AVX-512VL forms. This chunk is a large catalog of accepted instruction spellings rather than program logic; `_start:` is just an anchor for emitting code.
- **Important symbols/configuration:** Only visible symbol is `_start`. The file is `.text` only. The dominant “configuration” is encoded in operand syntax:
  - Masked destinations like `{%k7}` and zero-masking `{%k7}{z}`
  - VL-width variants using `%xmm*` and `%ymm*` only, matching AVX512VL
  - Memory broadcast forms like `(%eax){1to2}`, `{1to4}`, `{1to8}`
  - Boundary displacement cases annotated `Disp8`, e.g. `2032/2048`, `4064/4096`, `-2048/-2064`, which exercise compressed displacement encoding thresholds
  - Immediate-controlled forms using both hex and decimal immediates, e.g. `$0xab`, `$123`
  - 32-bit addressing modes, including scaled indexed forms and gather/scatter vector-index addressing
- **Dependencies:** Depends on GAS’s i386 front end recognizing AVX-512 register classes (`%k*`, `%xmm*`, `%ymm*`), EVEX masking/zeroing/broadcast syntax, and 32-bit addressing restrictions. Practical test usefulness also depends on companion testsuite expectation files or harness logic, but those are not visible here.
- **Integration role:** This is a parser/encoder regression corpus for binutils `gas/testsuite/gas/i386`. It stresses many instruction families visible in the chunk:
  - FP arithmetic and compare ops: `vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vmax*`, `vmin*`, `vsqrt*`, `vrcp14*`, `vrsqrt14*`
  - Conversions: `vcvt*`, `vcvtt*`, `vpmov*`
  - Blend/compress/expand/permutation/shuffle: `vblendm*`, `vcompress*`, `vexpand*`, `vperm*`, `vshuf*`, `vpunpck*`
  - Integer ALU/logic/tests: `vpadd*`, `vpsub*`, `vpand*`, `vpor*`, `vpxor*`, `vptestm*`, `vpcmp*`
  - FMA families: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, including `132/213/231` encodings and addsub variants
  - Gather/scatter: `vgather*`, `vpgather*`, `vscatter*`, `vpscatter*`
- **Risks / what this chunk is good at catching:**  
  - Off-by-one bugs in EVEX disp8 scaling for different element sizes and vector widths  
  - Incorrect acceptance/rejection of mask/broadcast combinations  
  - Mis-encoding of immediate forms and lane-width-specific mnemonics  
  - Parser bugs around 32-bit addressing with vector-indexed gather/scatter operands  
  - The chunk is only a partial view, so any conclusions about overall coverage or expected failures are incomplete.
- **Study notes:** Read this as a matrix, not line-by-line logic. Each mnemonic is exercised across register vs memory inputs, mask vs mask+zero, broadcast vs non-broadcast, XMM vs YMM VL widths, and disp8 boundary addresses. The repetition is intentional: it documents which operand combinations GAS is expected to encode for AVX512F/VL in 32-bit mode.

### Chunk 2: `chunk-16c5adf111d6-00002-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s`

This chunk is a dense GNU `gas` i386 testsuite input covering AVX-512 `F+VL` encodings for `xmm`/`ymm` forms under 32-bit addressing. Its main purpose is breadth: enumerate many legal operand combinations so the assembler/parser/encoder can be checked against masked EVEX forms, zero-masking, broadcasts, immediate operands, memory operands, and compressed displacement edge cases.

Important visible configuration and symbols:
- The chunk starts in AT&T syntax, then explicitly switches with `.intel_syntax noprefix`.
- Mask registers are exercised heavily: `{%k7}`, `{%k7}{z}`, `{k7}`, and result-mask outputs like `%k5{%k7}` / `k5{k7}`.
- Vector widths are limited to `xmm` and `ymm`, matching AVX-512VL coverage rather than `zmm`.
- 32-bit addressing modes are stressed with `eax/ecx/edx/esp/esi/ebp` and scaled-index forms like `-123456(%esp,%esi,8)` and `[esp+esi*8-123456]`.
- Broadcast forms appear throughout: `{1to2}`, `{1to4}`, `{1to8}` and Intel-syntax `QWORD BCST`.
- Many lines are annotated `Disp8`, showing deliberate testing of EVEX compressed displacement boundaries such as `2032/2048`, `4064/4096`, `508/512`, `1016/1024`, and negative counterparts.

Instruction coverage in this chunk is extremely broad:
- Shuffle/permute families: `vshuff*`, `vshufi*`, `vperm*`, `vpermi2*`, `vpermt2*`, `vpermil*`.
- Arithmetic/logical/vector FP: `vadd*`, `vdiv*`, `vmul*`, `vmax*`, `vmin*`, `vblendm*`, `vpand*`.
- Conversion and rounding: `vcvt*`, `vcvttp*`, `vrndscale*`, `vfixupimm*`, `vgetexp*`, `vgetmant*`.
- Compress/expand/move/broadcast: `vcompress*`, `vexpand*`, `vpcompress*`, `vpexpand*`, `vmov*`, `vbroadcast*`, `vpbroadcast*`.
- Integer ops and comparisons: `vpadd*`, `vpabs*`, `vpcmp*`, `vpcmpeq*`, `vpcmpgt*`, `vpmax*`, `vpmin*`, `vpmovsx*`.
- FMA/FMSUB variants and gather forms: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, `vgather*`, `vpgather*`.

Dependencies and integration role visible from the source:
- This assembly depends on `gas` understanding both AT&T and Intel syntax in one file.
- It exercises the i386 backend’s EVEX operand validation and encoding logic, especially for AVX-512VL memory tuple semantics.
- Because it is pure assembly test input, its integration role is to feed the assembler with representative AVX-512VL cases rather than implement runtime behavior.

Risks and edge cases worth noting:
- The chunk is partial and begins mid-stream (`sp8` / truncated context), so file-level setup and any trailing assertions are not visible.
- Coverage is intentionally repetitive; maintenance risk is drift between similar AT&T and Intel syntax blocks.
- Boundary values are critical here: small edits to displacement constants, broadcast tuple sizes, or operand order could silently stop testing the intended EVEX compressed-displacement path.
- Some mnemonics vary only by suffix or operand class (`d/q`, `ps/pd`, signed/unsigned convert/compare), so copy/paste mistakes are an obvious hazard.

Study notes:
- Read this as an encoding matrix, not algorithmic code.
- The comments `Disp8` are high-signal: they mark the exact lines targeting compressed displacement acceptance.
- The mid-file `.intel_syntax noprefix` split shows the same feature set being validated across both parser frontends.
- For understanding AVX-512VL support in `gas`, focus on operand pattern categories: register-register, register-memory, masked store/load, broadcast memory, immediate forms, and gather/scatter-style addressing.

### Chunk 3: `chunk-16c5adf111d6-00003-of-00003`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl.s`

This chunk is a large GNU `gas` i386 testsuite input for AVX-512 Foundation with Vector Length extensions (`AVX512{F,VL}`), focused on EVEX-encoded `xmm`/`ymm` forms in 32-bit addressing mode. It is not algorithmic code; it is a dense acceptance/encoding matrix covering many instruction families, including sign/zero-extension moves (`vpmovsx*`, `vpmovzx*`), arithmetic/logic (`vpmuldq`, `vpmulld`, `vpord`, `vpxord`, `vsub*`), shifts/rotates (`vpsll*`, `vpsrl*`, `vpsra*`, `vprol*`, `vpror*`), permutes/shuffles (`vshuf*`, `vperm*`, `vpermi2*`, `vpermt2*`, `valignq`), floating-point math (`vrcp14*`, `vrsqrt14*`, `vsqrt*`, `vscalef*`, `vrndscale*`, `vfixupimm*`), mask-producing tests (`vptestm*`, `vptestnm*`), scatter/compress/store forms, and conversion/narrowing instructions.

Important visible test symbols/configuration are operand decorators and addressing variants rather than labels: mask registers like `{k7}` and `{k1}`, zeroing `{z}`, broadcast forms like `[eax]{1to4}` and `QWORD BCST ... {1to2}`, immediate operands in both hex and decimal (`0xab`, `123`), and comments such as `Disp8` marking compressed-displacement boundary cases. The repeated memory operands around `+/-508`, `+/-1016`, `+/-2032`, `+/-4064` strongly suggest deliberate EVEX disp8*N boundary coverage by element width/vector width. Dependencies visible in the chunk are the `gas` x86 parser/encoder’s AVX-512 operand validation rules: register class matching, mask/zeroing legality, broadcast legality, memory-size keywords (`XMMWORD PTR`, `YMMWORD PTR`, `QWORD PTR`, etc.), and 32-bit effective addresses using GPRs and vector-indexed scatter syntax like `[ebp+xmm7*8-123]{k1}`.

Its integration role is as regression data for the assembler backend: if parsing or encoding rules for AVX-512VL/EVEX change, this file should catch mismatches across many operand combinations. Main risks are maintenance and observability: the file is exhaustive but highly repetitive, so missing coverage is hard to spot manually, comments are advisory rather than executable assertions, and from this partial view alone we cannot confirm the surrounding directives, expected-output pairing, or whether negative cases exist elsewhere. Study notes: read it as a coverage grid, not as instruction semantics; track each family by dimensions of vector width, masking, zeroing, register vs memory source, broadcast, immediate, and displacement-boundary probes.
