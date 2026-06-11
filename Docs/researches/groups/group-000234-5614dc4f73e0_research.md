## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512dq_vl.s`
Purpose: large positive-coverage assembler input for 32-bit AVX512DQ+VL encodings. It exercises a broad slice of EVEX forms for XMM/YMM-width instructions, then repeats the same space in Intel syntax.

Important symbols/configuration: `.text`, `_start`, and a mid-file `.intel_syntax noprefix` switch. The file stresses masked destinations `{%k7}`/`{k7}`, zero-masking `{z}`, broadcast memory forms `{1to2}/{1to4}/{1to8}`, immediate fields (`$0xab`, `$123`), and disp8 boundary values such as `2032/2048`, `4064/4096`, `508/512`, and matching negative offsets. It also uses GAS-specific mnemonic variants like `...x`/`...y` on some AT&T forms to pin operand-width interpretation.

Dependencies: depends on GAS i386 EVEX parsing/encoding, register-mask parsing, broadcast syntax, memory addressing, and dual AT&T/Intel syntax support. The opcode set spans conversions, broadcasts, extracts/inserts, classification, logical ops, range/reduce ops, truncating converts, and mask-vector moves.

Integration role: this is a parser/encoder regression corpus. Its value is breadth: one source file covers many AVX512DQ/VL instruction families and operand-mode combinations without needing runtime execution.

Risks: it is purely a positive assembly corpus; no visible negative cases or expected disassembly sidecar is shown here. The file is also high-maintenance because mnemonic aliases, boundary displacements, and EVEX feature interactions are easy to regress when parser tables change.

Study notes: read it as a matrix, not as algorithms. The recurring pattern is register form, masked form, masked-zero form, memory form, large displacement, compressed-disp boundary, broadcast form, then Intel-syntax mirror. The disp8 values are especially important because they verify compressed displacement scaling per element width.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512er-rcig.s`
Purpose: focused test for AVX512ER instructions that accept the `{sae}` embedded-rounding/control decoration in RCIG-style forms.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. Only ten instruction families appear: `vexp2ps/pd`, `vrcp28ps/pd/ss/sd`, and `vrsqrt28ps/pd/ss/sd`. The scalar forms also include masking on the destination.

Dependencies: depends on GAS support for AVX512ER feature gating, `{sae}` parsing, and Intel-vs-AT&T ordering for RCIG operands.

Integration role: narrow syntax regression test ensuring `{sae}` is accepted on the ER subset in both syntaxes.

Risks: coverage is intentionally minimal. It checks accepted spellings, but not memory forms, broadcast, displacement edges, or rejection of invalid RC combinations.

Study notes: compare this with `avx512er.s`; this file isolates the RCIG decoration, while the larger file covers the full operand surface.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512er.s`
Purpose: broad 32-bit AVX512ER syntax/encoding corpus covering both normal and `{sae}` forms.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. It tests `vexp2*`, `vrcp28*`, and `vrsqrt28*` across ZMM vector and scalar XMM forms, with mask use on eligible destinations. Memory operands cover ordinary addressing, large indexed offsets, broadcast forms like `{1to16}`/`{1to8}`, and compressed-disp boundary values such as `8128/8192`, `508/512`, and `1016/1024`.

Dependencies: relies on GAS EVEX support for AVX512ER, mask parsing, SAE parsing, compressed displacement scaling, and mirrored AT&T/Intel syntax handling.

Integration role: complements the RCIG-only file by checking the full accepted operand space for AVX512ER in 32-bit mode.

Risks: like most tests here, it is source-only and positive-only. The file validates assembler acceptance and encoding paths, but visible content does not check objdump round-trip or invalid combinations.

Study notes: the structure is regular by instruction family. The disp8 thresholds differ by element size, so the numeric offsets are part of the test signal, not arbitrary constants.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-16bit.s`
Purpose: run AVX512F coverage in 16-bit assembly mode.

Important symbols/configuration: `.code16` and `.include "avx512f.s"`. There is no local instruction body; the mode switch is the substance of the file.

Dependencies: depends directly on the included `avx512f.s` source and on GAS handling of AVX512F encodings under 16-bit code mode.

Integration role: wrapper file that reuses a shared AVX512F corpus in a different assembler mode, avoiding duplication.

Risks: because the included file is not shown here, this file alone does not reveal exact instruction coverage. Any change in `avx512f.s` implicitly changes this test.

Study notes: the main point is mode reuse. When reading the testsuite, treat this as a configuration adapter rather than a standalone opcode test.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-nondef.s`
Purpose: test EVEX encodings where non-default or unusual bit settings matter, especially for objdump/disassembly correctness and operand validation.

Important symbols/configuration: uses ordinary mnemonics for reference, then raw `.insn` and `.byte` to force encodings that normal syntax would not emit or would reject. Comments document the intended unusual state: non-null RC, specific `EVEX.{B,R'}` settings, illegal broadcast on `vpmovdb`, EVEX.z set where it should not be meaningful, missing/invalid gather index/mask setups, and non-zero `EVEX.aaa` on instructions that normally do not use masking.

Dependencies: depends on GAS `.insn` support for explicit EVEX forms and on objdump correctly decoding these non-canonical bytes. It also touches address parsing edge cases, including 16-bit addressing in a gather form.

Integration role: this is a binary-tooling regression source more than a normal syntax test. It forces corner encodings that assembler front-end syntax alone cannot express.

Risks: comments indicate some lines are intentionally impossible in normal syntax, so the file’s meaning depends on detailed EVEX knowledge. Raw bytes are opaque and easier to break during refactors.

Study notes: this is the file to study for EVEX control-bit semantics rather than opcode coverage. The `.insn` directives encode the test intent more directly than the mnemonic text.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-opts.s`
Purpose: verify optional mnemonic spellings for AVX512F moves, especially `.s` suffixed forms versus plain mnemonics.

Important symbols/configuration: `.text`, `_start`, `.intel_syntax noprefix`, and `{evex}` forcing on `vmovq`. The file pairs forms like `vmovapd.s` with `vmovapd`, and does the same across `vmovap*`, `vmovdqa*`, `vmovdqu*`, `vmovsd`, `vmovss`, `vmovupd`, and `vmovups`, including masked and masked-zero variants.

Dependencies: depends on GAS mnemonic aliasing/option parsing and EVEX selection logic, plus syntax parity between AT&T and Intel modes.

Integration role: regression test for alternate accepted spellings and instruction-selection options, not for deep operand diversity.

Risks: it checks acceptance/equivalence of spellings but not visible output equivalence. The narrow focus means it will not catch unrelated EVEX encoding regressions.

Study notes: the repeated paired lines are the key signal: same operands, different mnemonic spelling. `{evex}` on `vmovq` suggests explicit encoding-family selection is also under test.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-plain.s`
Purpose: verify that enabling `.arch .avx512f` also permits related instructions from VAES, GFNI, and VPCLMULQDQ, then compare with explicit per-feature enables.

Important symbols/configuration: `.arch generic32`, `.arch .avx512f`, later `.arch .vaes`, `.arch .gfni`, `.arch .vpclmulqdq`, and `_start`. The tested instructions are `vaesenc`, `vgf2p8mulb`, and `vpclmulqdq`, followed by `.p2align 4,0`.

Dependencies: depends on GAS architecture-feature gating and feature implication logic, not on complex EVEX operand parsing.

Integration role: feature-flag coverage. It checks whether instruction availability tracks architectural enablement as expected.

Risks: very small corpus. It proves a few representative instructions only, so broader feature-implication behavior is outside the visible scope.

Study notes: this file is about `.arch` state transitions, not instruction encoding variety. The repeated instructions under narrower feature flags help isolate which feature bit authorizes each mnemonic.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-rcig.s`
Purpose: focused AVX512F test for RCIG/SAE-capable forms in 32-bit mode across compare, conversion, exponent/mantissa, min/max, fixup, and rounding instructions.

Important symbols/configuration: `.text`, `_start`, and `.intel_syntax noprefix`. It stresses `{sae}` placement with immediate-bearing instructions like `vcmpp*`, `vcvtps2ph`, `vgetmant*`, `vfixupimm*`, and `vrndscale*`, plus scalar masked forms and integer-destination converts like `vcvttsd2si` and `vcvttsd2usi`.

Dependencies: depends on GAS handling of EVEX RC/SAE modifiers, immediate parsing, mask syntax on scalar forms, and Intel/AT&T operand-order differences.

Integration role: this is the AVX512F analogue of the ER RCIG tests, but over a much broader instruction set. It is likely aimed at encoder-table correctness for special rounding-control forms.

Risks: it is heavily syntax-oriented. The visible source does not verify that illegal SAE placements are rejected, nor does it cover memory operands for most instructions.

Study notes: watch how `{sae}` moves position between AT&T and Intel forms. The pairings of `0xab` and `123` are simple immediate-encoding probes, not semantic value tests.

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f-ymm.s`
Purpose: tiny coverage file for YMM-to-ZMM AVX512F forms that extend or convert vector widths.

Important symbols/configuration: `.text`, `.arch generic32`, `.arch .avx512f`, label `ymm:`, and four instructions: `vpmovzxbd`, `vpmovzxwd`, `vcvtps2pd`, `vcvtpd2ps`.

Dependencies: depends on GAS architecture gating and operand-width validation for mixed-width YMM/ZMM forms.

Integration role: targeted smoke test for a small subset of width-expanding AVX512F instructions that could be missed in broader ZMM-centric corpora.

Risks: extremely narrow. It does not exercise masks, memory operands, broadcast, or syntax variants.

Study notes: the file’s value is operand-shape specificity. Each instruction uses a mixed-width source/destination pair, so it is mainly guarding width-table entries.
