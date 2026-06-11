## `sources/llvm-project/llvm/test/MC/X86/MMX-64.s`
- Purpose: large MC encoding regression test for x86-64 MMX instructions. It checks `llvm-mc -triple x86_64-unknown-unknown --show-encoding` output against expected bytes.
- Important coverage: scalar/system-like `emms`; MMX moves (`movd`, `movq`, `movntq`, `maskmovq`); arithmetic/packing/compare/logical ops; shuffle/shift forms with immediates; memory addressing variants including disp32 absolute, base, base+index, signed 8-bit displacements, and a few extended GPR cases (`%r13d`, `%r15d`) for `movd`.
- Integration role and study notes: this file exercises the X86 MC parser/printer and encoder across many opcode maps (`0F`, `0F 71/72/73`, etc.). Main risk is maintenance drift: the file is exhaustive but repetitive, so missing a new addressing/form variant is easy; use it as a catalog of how LLVM expects MMX encodings and operand order to print.

## `sources/llvm-project/llvm/test/MC/X86/PKU-32.s`
- Purpose: minimal 32-bit encoding test for Protection Keys User instructions `rdpkru` and `wrpkru`.
- Important symbols/configuration: `RUN` uses `llvm-mc` with `-triple i386-unknown-unknown`; expected encodings are fixed `0f 01 ee` and `0f 01 ef`.
- Integration role and risks: validates parser + encoder acceptance in 32-bit mode only. Coverage is intentionally tiny; it does not test diagnostics, feature gating, or disassembly.

## `sources/llvm-project/llvm/test/MC/X86/PKU-64.s`
- Purpose: 64-bit counterpart of the PKU encoding test.
- Important symbols/configuration: same instruction bytes as 32-bit, but under `-triple x86_64-unknown-unknown`.
- Integration role and risks: confirms mode-independent opcode emission for these no-operand instructions. Narrow scope means regressions in feature predicates or objdump rendering would need separate tests.

## `sources/llvm-project/llvm/test/MC/X86/POPCNT-32.s`
- Purpose: verifies 32-bit `popcnt` encodings for word and dword operand sizes.
- Important coverage: register-register and memory-source forms; multiple addressing modes (`4096(%eax)`, base+index, base+index*4); prefix interactions are explicit: `f3` for POPCNT and `66 f3` for 16-bit.
- Integration role and study notes: useful reference for operand-size selection in MC. It does not test 64-bit `popcntq`, feature checks, or semantic aliases.

## `sources/llvm-project/llvm/test/MC/X86/POPCNT-64.s`
- Purpose: verifies x86-64 `popcntw`, `popcntl`, and `popcntq` encodings including REX usage.
- Important coverage: extended register `%r13` family, memory operands, and prefix stacking (`66`, `f3`, REX, `0f b8`).
- Integration role and risks: ensures operand-size and register-extension logic compose correctly. Coverage is still encoding-only; there is no relocation or assembler diagnostic validation.

## `sources/llvm-project/llvm/test/MC/X86/PPRO-32.s`
- Purpose: regression test for Pentium Pro-era instructions in 32-bit mode: integer `cmov*`, x87 `fcmov*`/`fcomi*`, `sysenter`, `sysexitl`, and `ud2`.
- Important coverage: one representative register form for each conditional move opcode and several x87 stack-register opcodes, plus system instructions with fixed encodings.
- Integration role and study notes: this is effectively a compact opcode table sanity test for old instruction families. Risk is shallow operand coverage: only reg-reg `cmov` is checked, not memory-source forms.

## `sources/llvm-project/llvm/test/MC/X86/PPRO-64.s`
- Purpose: x86-64 version of the PPRO instruction test.
- Important coverage: same opcode families, but integer `cmov*` uses `%r13d` to force REX prefixes; includes both `sysexitl` and `sysexitq`, showing `REX.W` changes only the latter.
- Integration role and risks: validates 64-bit encoding paths while reusing the same architectural instruction family. x87/system instructions are unchanged, so this file mainly matters for REX interactions.

## `sources/llvm-project/llvm/test/MC/X86/PREFETCH-32.s`
- Purpose: checks 32-bit encodings for software prefetch families: `prefetch`, `prefetchnta`, `prefetcht0/1/2`, `prefetchw`, `prefetchwt1`.
- Important coverage: absolute disp32, base-only, base+index, base+index*4, positive and negative displacements; opcode-group selector differences are encoded in ModRM.
- Integration role and risks: good map of how LLVM spells older and newer prefetch mnemonics. Visible risk: the `prefetchwt1 64(%edx,%eax)` `CHECK` line is malformed/incomplete, so that case may be weakly asserted or fail unexpectedly depending on FileCheck behavior.

## `sources/llvm-project/llvm/test/MC/X86/PREFETCH-64.s`
- Purpose: x86-64 encoding test for data and instruction prefetch mnemonics.
- Important coverage: `prefetch*`, `prefetchw`, `prefetchwt1`, and newer `prefetchit0/prefetchit1`; memory forms cover absolute disp32 and RIP-like x86-64 addressing via base/index forms, though not `%rip` here.
- Integration role and study notes: validates opcode-group selector mapping in 64-bit mode and extends coverage to instruction-cache prefetch opcodes. Compared with the 32-bit file, this one is cleaner and more complete.

## `sources/llvm-project/llvm/test/MC/X86/RDPMC-32.s`
- Purpose: single-instruction 32-bit encoding test for `rdpmc`.
- Important symbols/configuration: fixed opcode `0f 33`, assembled under `i386-unknown-unknown`.
- Integration role and risks: catches accidental opcode/parser regressions for a privileged-ish read instruction, but nothing else.

## `sources/llvm-project/llvm/test/MC/X86/RDPMC-64.s`
- Purpose: 64-bit counterpart of the `rdpmc` encoding test.
- Important coverage: confirms identical encoding under `x86_64-unknown-unknown`.
- Integration role and risks: same narrow role as the 32-bit file; no operand, relocation, or disassembly edge cases.

## `sources/llvm-project/llvm/test/MC/X86/RDPRU.s`
- Purpose: combined encoding and disassembly test for `rdpru` in both 32-bit and 64-bit modes.
- Important symbols/configuration: multiple `RUN` lines check both `--show-encoding` and round-trip object disassembly via `llvm-objdump`; the shared expected opcode is `0f 01 fd`.
- Integration role and study notes: stronger than the simple encoding-only tests because it validates both assembler emission and disassembler recognition. Good template for instructions where round-trip correctness matters.

## `sources/llvm-project/llvm/test/MC/X86/RDRAND-32.s`
- Purpose: minimal 32-bit encoding test for `rdrandl`.
- Important coverage: one destination register form, opcode `0f c7 /6` manifested as `0f c7 f0`.
- Integration role and risks: enough to pin mnemonic-to-opcode mapping, but not size variants or feature diagnostics.

## `sources/llvm-project/llvm/test/MC/X86/RDRAND-64.s`
- Purpose: x86-64 `rdrand` encoding coverage for 16-, 32-, and 64-bit destination sizes.
- Important coverage: `%r13w`, `%r13d`, `%r13` show prefix interaction among `66`, REX, and opcode `0f c7 /6`.
- Integration role and study notes: useful reference for destination-size spelling in LLVM AT&T syntax. No memory forms exist, so the file is appropriately small.

## `sources/llvm-project/llvm/test/MC/X86/RDSEED-32.s`
- Purpose: minimal 32-bit encoding test for `rdseedl`.
- Important coverage: one register destination using opcode-group variant `/7` (`0f c7 f8`).
- Integration role and risks: pins the `rdseed` subopcode distinct from `rdrand`, but only in one width.

## `sources/llvm-project/llvm/test/MC/X86/RDSEED-64.s`
- Purpose: x86-64 `rdseed` test across word/dword/qword destination sizes.
- Important coverage: `%r13w`, `%r13d`, `%r13`; demonstrates prefix layering analogous to `RDRAND-64.s` but with `/7`.
- Integration role and study notes: complements the RDRAND tests by asserting the same opcode family with a different ModRM.reg extension.

## `sources/llvm-project/llvm/test/MC/X86/RDTSCP-32.s`
- Purpose: single-instruction test for `rdtscp` in 32-bit mode.
- Important symbols/configuration: fixed encoding `0f 01 f9`.
- Integration role and risks: basic parser/encoder guard only.

## `sources/llvm-project/llvm/test/MC/X86/RDTSCP-64.s`
- Purpose: 64-bit counterpart of the `rdtscp` encoding test.
- Important coverage: identical opcode under a 64-bit triple.
- Integration role and risks: same limited scope as the 32-bit variant.

## `sources/llvm-project/llvm/test/MC/X86/RDWRFSGS-64.s`
- Purpose: verifies x86-64 FSGSBASE instruction encodings: `rdfsbase*`, `rdgsbase*`, `wrfsbase*`, `wrgsbase*`.
- Important coverage: 32-bit and 64-bit destination/source register widths via `%r13d` and `%r13`, using `f3 0f ae` plus REX/ModRM differences.
- Integration role and study notes: this is primarily a prefix/REX correctness test for a tightly related instruction family. There is no 32-bit companion here, reflecting visible scope only.

## `sources/llvm-project/llvm/test/MC/X86/RTM.s`
- Purpose: checks Intel RTM instruction encodings: `xabort`, `xbegin`, `xend`, `xtest`.
- Important coverage: `xabort` immediate byte, fixed no-operand opcodes, and `xbegin` with wildcard bytes `A` because its relative displacement is fixup-dependent.
- Integration role and risks: important example of using non-literal `FileCheck` bytes for relocatable branch-like encodings. It validates encoding shape, not the exact branch delta computation.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/evex-mem.s`
- Purpose: relocation/disassembly regression for EVEX-encoded memory operands using RIP-relative references.
- Important symbols/configuration: object emission plus `llvm-objdump -dr`; expected relocation for each memory reference is `R_X86_64_PC32 foo-0x4`; includes explicit `{evex} vucomiss`.
- Integration role and study notes: this file ties encoder output to ELF relocation choice, not just raw bytes. It is especially relevant for new EVEX scalar/memory forms where relocation plumbing can regress separately from opcode emission.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/fixup-overflow-32.s`
- Purpose: negative test for 16-bit code fixup overflow diagnostics in 32-bit-targeted assembler mode with `.code16`.
- Important symbols/configuration: Intel syntax, short source with `jmp foo+0x10001` and `jmp foo+0x10002`; `not llvm-mc` expects failure text, specifically “value of 65536 is too large for field of 2 bytes”.
- Integration role and study notes: asserts assembler diagnostics at the boundary, not successful encoding. Useful for understanding LLVM’s field-size overflow reporting in mixed-mode assembly.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/fixup-overflow.s`
- Purpose: broader x86-64 overflow-diagnostic test for absolute and RIP-relative fixups.
- Important coverage: `.set` symbols at signed/unsigned 32-bit boundaries, `.long`/`.quad`, `mov rcx, sym` cases, and RIP-relative displacements using huge `.space` to force `±2^31` edges; comments document GAS compatibility expectations for `R_X86_64_32S`.
- Integration role and risks: this is one of the more ABI-relevant tests because it locks down relocation range checking and diagnostic wording. The giant `.space` directives are intentional and should not be “optimized away” mentally; they define the displacement boundary conditions.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/jcxz-loop-overflow.s`
- Purpose: negative test for 8-bit PC-relative overflow on `jecxz`, `jrcxz`, `loop`, `loope`, `loopne`.
- Important symbols/configuration: alignment directives create precise distances; expected diagnostics include concrete out-of-range values like `253` and `-267`.
- Integration role and study notes: validates that LLVM computes displacement from end-of-instruction correctly for each opcode length. This is a targeted branch-fixup boundary test, not a general jump test.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/x86-16.s`
- Purpose: verifies 16-bit-mode relocation/disassembly for forced 32-bit displacement branches using `{disp32}` and `.d32` suffixes.
- Important coverage: `jmp` and `je` before/after label `foo`; objdump output shows `e9` and `0f 84` with 32-bit-style displacements under code16 triple.
- Integration role and study notes: useful for understanding LLVM’s explicit displacement-size controls in AT&T-like syntax. It checks both spellings (`{disp32}` and `jmp.d32`/`je.d32`) as equivalent encodings.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/x86-32.s`
- Purpose: 32-bit relocation/disassembly counterpart to the code16 displacement test, with an extra 8-bit relocation case.
- Important coverage: `{disp32}`/`.d32` for `jmp` and `je`, plus `rorl $foo, (%ebx)` expecting an `R_386_8 .text` relocation on the immediate field.
- Integration role and study notes: shows that LLVM supports symbol-valued immediates even in small fields when relocation type allows it. The last case is ABI/tooling-relevant because it asserts relocation type, not just bytes.

## `sources/llvm-project/llvm/test/MC/X86/Relocations/x86-64.s`
- Purpose: large x86-64 relocation test covering RIP/EIP-relative memory operands, GOTPCRELX, and VEX-encoded memory references.
- Important coverage: `R_X86_64_PC32` addend conventions (`foo-0x4`, `foo-0x5`, `foo-0x8`) for loads/stores and immediate-to-memory forms; `R_X86_64_REX_GOTPCRELX`; `%rip` and address-size-override `%eip`; `pshufb`, FMA3 `vfmadd*` cases from PR15040, and same-section backward references `l1/l2`.
- Integration role and study notes: this is the key relocation ABI regression file in the set. Study the addend pattern: it depends on instruction length and where the displacement field begins, which is why similar-looking instructions have different `foo-0xN` expectations.

## `sources/llvm-project/llvm/test/MC/X86/SHA-32.s`
- Purpose: 32-bit encoding coverage for Intel SHA extensions: `sha1msg1/2`, `sha1nexte`, `sha1rnds4`, `sha256msg1/2`, `sha256rnds2`.
- Important coverage: memory and register source forms, immediate byte on `sha1rnds4`, and varied addressing modes including absolute disp32 and indexed memory.
- Integration role and risks: strong opcode-map coverage for `0f 38` and `0f 3a` families. Visible risk: one duplicated `sha1msg1 %xmm1, %xmm1` block has an incomplete `CHECK: encoding: [0x0f,` line before the full check, which weakens readability and may hide accidental formatting issues.

## `sources/llvm-project/llvm/test/MC/X86/SHA-64.s`
- Purpose: x86-64 version of the SHA extension encoding tests.
- Important coverage: same SHA instruction families as 32-bit, but stresses REX prefix behavior via `%xmm15` versus `%xmm6`, plus 64-bit addressing forms with signed 8-bit displacements.
- Integration role and study notes: this file is valuable for seeing how extended XMM registers alter prefix bytes in legacy SSE-style opcode maps. It remains encoding-only; no round-trip or feature checks are present.

## `sources/llvm-project/llvm/test/MC/X86/SNP-32.s`
- Purpose: 32-bit encoding test for AMD SNP `pvalidate`.
- Important coverage: both bare mnemonic and explicit operand form `pvalidate %eax, %ecx, %edx` are expected to encode identically.
- Integration role and study notes: this suggests LLVM’s assembler treats the operands as implicit/optional syntax for the same fixed instruction encoding. The file does not test invalid operand combinations.

## `sources/llvm-project/llvm/test/MC/X86/SNP-64.s`
- Purpose: x86-64 encoding test for AMD SNP-related instructions `rmpupdate`, `psmash`, `pvalidate`, `rmpadjust`, `rmpquery`.
- Important coverage: each instruction appears both with explicit architecturally named registers and as a bare mnemonic, always expecting the same fixed encoding.
- Integration role and risks: useful for validating optional-operand syntax normalization in the assembler. The main risk is that operand spellings could be accepted but ignored; this file intentionally asserts that behavior rather than semantic operand checking.

## `sources/llvm-project/llvm/test/MC/X86/SSE-32.s`
- Purpose: broad 32-bit SSE/SSE1 encoding regression covering arithmetic, comparisons, moves, conversions, MMX-SSE crossover ops, and fences.
- Important coverage: packed/scalar variants (`addps`/`addss`, etc.), immediate-bearing ops (`cmpeq*`, `shufps`), MMX interop (`cvtpi2ps`, `cvtps2pi`, `pinsrw`, `pextrw`, `pmovmskb`), and many memory addressing modes including absolute disp32.
- Integration role and study notes: this acts as a dense opcode matrix for legacy SSE encodings and operand-order conventions. Because it is huge and repetitive, it is best used as a reference for representative forms rather than trying to memorize every case.

## `sources/llvm-project/llvm/test/MC/X86/SSE-64.s`
- Purpose: x86-64 counterpart to the SSE encoding matrix, emphasizing 64-bit addressing and REX interactions.
- Important coverage: same major SSE families plus 64-bit scalar-int conversions (`cvtsi2ssq`, `cvtss2si`/`cvttss2si` into `%r13d`/`%r15`), extended GPR destinations for `movmskps`, `pextrw`, `pmovmskb`, and signed 8-bit displacement addressing.
- Integration role and study notes: this file is especially useful for studying how legacy SSE opcodes coexist with REX.W and extended registers. It complements, rather than replaces, the 32-bit file because some conversions and destination register behaviors are x86-64-specific.
