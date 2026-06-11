## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-32-intel.s`
- Purpose: exhaustive `llvm-mc`/`FileCheck` regression test for AVX10.2 conversion instructions in 32-bit mode with Intel syntax.
- Configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. The file is encoding-driven; every case pairs printed assembly with exact EVEX byte sequences.
- Important instruction families: `vcvt2ps2phx`, `vcvtbiasph2bf8`, `vcvtbiasph2bf8s`, `vcvtbiasph2hf8`, `vcvtbiasph2hf8s`, `vcvthf82ph`, `vcvt2ph2bf8`, `vcvt2ph2bf8s`, `vcvt2ph2hf8`, `vcvt2ph2hf8s`, `vcvtph2bf8`, `vcvtph2bf8s`, `vcvtph2hf8`, `vcvtph2hf8s`.
- Coverage focus: `xmm`/`ymm`/`zmm` widths, `{k7}` masking, `{z}` zeroing, `{rn-sae}`/`{rz-sae}` rounding controls where legal, scalar broadcast forms like `{1to4}`/`{1to8}`/`{1to16}`/`{1to32}`, and varied 32-bit addressing/displacements.
- Dependencies and integration role: depends on the X86 MC parser, EVEX encoder, Intel-syntax printer, and FileCheck text matching. It locks down syntax acceptance plus exact machine-code emission for new AVX10.2 convert opcodes.
- Risks: purely positive tests; no diagnostics or semantic execution checks. The file is highly repetitive, so omissions or copy/paste drift are possible despite the breadth.
- Study notes: good file for learning how EVEX fields change with vector length, masking/zeroing, broadcast, and memory tuple type; the displacement limits show tuple-scaling behavior for different operand widths.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-att.s`
- Purpose: 64-bit AT&T-syntax encoding test for the same AVX10.2 conversion family, validating parser, printer, and encoder behavior under `x86_64`.
- Configuration: `llvm-mc -triple x86_64 --show-encoding %s | FileCheck %s`. Operand order is AT&T-style, so this complements the Intel-syntax coverage instead of duplicating it.
- Important symbols: the same convert mnemonics as the 32-bit file, plus visible alias/specialized spellings in some memory forms such as `vcvtph2bf8x`/`y`, `vcvtph2bf8sx`/`sy`, `vcvtph2hf8x`/`y`, `vcvtph2hf8sx`/`sy`.
- Coverage focus: high-numbered vector registers (`%xmm22`..`%zmm24`), mask register `%k7`, RIP-relative addressing, extended GPRs (`%r8`, `%r14`), broadcasts, SAE controls, and large signed displacements in 64-bit addressing modes.
- Dependencies and integration role: exercises the 64-bit X86 MC assembler path, especially EVEX register encoding with extended register numbers and RIP-relative memory printing.
- Risks: still positive-only and byte-fragile; alias-heavy cases add maintenance risk because spelling and canonicalization changes can break many checks at once.
- Study notes: useful for comparing how the same opcode family looks in AT&T operand order and how EVEX register-extension bits show up once registers move beyond the legacy `%xmm0-%xmm15` range.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2convert-64-intel.s`
- Purpose: 64-bit Intel-syntax counterpart to the AT&T file, validating the AVX10.2 conversion encodings under `x86_64`.
- Configuration: `-triple x86_64 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. This specifically checks Intel parser/printer behavior, not just the shared encoder.
- Important instruction families: same convert set as the other convert files, covering packed, biased, scalar-expansion, and reciprocal conversion directions between `ps`, `ph`, `bf8`, and `hf8`-named forms.
- Coverage focus: `xmm22`/`ymm22`/`zmm22` destinations, `{k7}` and `{z}`, SAE controls, RIP-relative broadcasts, 64-bit addressing with extended registers, and memory tuple variants across `word`, `dword`, `qword`, `xmmword`, `ymmword`, and `zmmword`.
- Dependencies and integration role: ties together the 64-bit Intel parser with the X86 EVEX encoder and assembly printer; it is the syntax-specific guardrail for the same opcodes covered in AT&T form.
- Risks: repetitive positive checks only; semantic bugs or rejected-invalid-form regressions would not be caught here. The file also relies on exact printed mnemonic spelling, so printer changes are high impact.
- Study notes: best read side-by-side with the 64-bit AT&T file to isolate syntax differences from encoding differences; the byte streams should stay stable while operand order and textual decorations change.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-att.s`
- Purpose: 32-bit AT&T-syntax MC test for AVX10.2 `vminmax*` instructions, including packed and scalar forms.
- Configuration: `llvm-mc -triple i386 --show-encoding`. Every case ends with immediate `123` (`0x7b`), making the file a direct check of opcode + EVEX prefix + immediate placement.
- Important instruction families: packed `vminmaxbf16`, `vminmaxpd`, `vminmaxph`, `vminmaxps`; scalar `vminmaxsd`, `vminmaxsh`, `vminmaxss`.
- Coverage focus: vector widths `xmm`/`ymm`/`zmm`, `{k7}` and `{z}`, `{sae}` on forms that support it, memory broadcasts, scalar memory operands, and displacement edge cases. Packed forms use opcode byte `0x52`; scalar forms use `0x53`.
- Dependencies and integration role: depends on X86 MC support for EVEX immediate-operand instructions and AT&T pretty-printing. It guards the new min/max instruction encodings and operand rules in 32-bit mode.
- Risks: immediate coverage is narrow, so only one legal immediate encoding pattern is exercised. The tests verify encoding shape, not the meaning of the immediate control bits or runtime min/max semantics.
- Study notes: this file is useful for spotting tuple-scaling and scalar-memory size effects; the smaller displacement limits on `sd`/`sh`/`ss` forms reflect narrower tuple types than the packed vector cases.

## `sources/llvm-project/llvm/test/MC/X86/avx10.2minmax-32-intel.s`
- Purpose: Intel-syntax version of the 32-bit AVX10.2 `vminmax*` encoding tests.
- Configuration: `-triple i386 -x86-asm-syntax=intel -output-asm-variant=1 --show-encoding`. It checks Intel operand order and modifier placement while reusing the same underlying opcode coverage.
- Important symbols: same packed/scalar minmax families as the AT&T file, always with immediate `123`; Intel syntax places the immediate last and keeps `{sae}` inline before that immediate where supported.
- Coverage focus: masks, zeroing, SAE, broadcasts, scalar vs packed memory forms, and varied 32-bit addressing expressions such as `[esp + 8*esi + 268435456]`, `[2*ebp - 512]`, and broadcasted `[eax]{1toN}` operands.
- Dependencies and integration role: validates the Intel parser/printer path for AVX10.2 min/max instructions, complementing the AT&T file so syntax regressions do not hide behind a shared encoder.
- Risks: same positive-only limitation as the AT&T file; no negative parsing cases and no execution semantics. Because this is largely a syntax mirror, a shared mistake across both files could still miss a deeper semantic issue.
- Study notes: good reference for Intel syntax ordering of EVEX decorations and for comparing how scalar `{sae}` forms differ textually from packed broadcast forms while still mapping to the same core opcode families.
