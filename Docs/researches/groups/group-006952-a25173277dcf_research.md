## `sources/llvm-project/llvm/test/MC/X86/AVXAES-32.s`
- Purpose: MC-layer encoding regression test for 32-bit AVX AES instructions.
- Important symbols/config: `// RUN: llvm-mc -triple i386-unknown-unknown --show-encoding %s | FileCheck %s`; checks `vaesdec`, `vaesdeclast`, `vaesenc`, `vaesenclast`, `vaesimc`, `vaeskeygenassist`.
- Dependencies: LLVM X86 MC assembler, VEX encoding support, FileCheck exact byte matching.
- Integration role: Verifies i386 encoder behavior across register, absolute-memory, base, base+index, positive/negative displacement, and immediate forms.
- Risks: Coverage is encoding-only; no decode/feature-gating assertions. `vaeskeygenassist` only uses immediate `$0`, so other imm8 values are not exercised.
- Study notes: Good reference for how 3-operand VEX AES forms map to opcodes `dc`..`df`/`db`, and how 32-bit absolute addresses are emitted.

## `sources/llvm-project/llvm/test/MC/X86/AVXAES-64.s`
- Purpose: 64-bit companion test for AVX AES encoding.
- Important symbols/config: Uses `-triple x86_64-unknown-unknown`; exercises low and high XMM registers (`%xmm6`, `%xmm15`) to force REX/VEX extension bits.
- Dependencies: Same MC/FileCheck pipeline, plus correct x86-64 addressing and register-extension handling.
- Integration role: Confirms VEX prefix fields for extended registers and 64-bit addressing forms: RIP-less absolute disp32, base, base+index, disp8 `64`, disp8 `-64`, register-only.
- Risks: Still assembler-encoding only; no invalid-form tests. Immediate coverage for `vaeskeygenassist` remains a single value.
- Study notes: Useful for seeing how high-register use changes the first VEX bytes (`0x62/0x42/0x63/0x43` patterns).

## `sources/llvm-project/llvm/test/MC/X86/BMI1-32.s`
- Purpose: 32-bit encoder test for BMI1 instructions.
- Important symbols/config: Checks `andnl`, `bextrl`, `blsil`, `blsmskl`, `blsrl` under i386 triple.
- Dependencies: X86 MC BMI1 instruction definitions, VEX integer encodings, FileCheck byte exactness.
- Integration role: Guards operand-order-sensitive encodings, especially `bextrl` vs unary-ish bit-manipulation ops, across memory and register sources.
- Risks: Only a subset of BMI1 is covered in this file; no `tzcnt` coverage here, and no negative tests for legacy-BMI mnemonic aliasing.
- Study notes: The file highlights that many BMI1 scalar integer ops use VEX encodings even for GPR-only instructions.

## `sources/llvm-project/llvm/test/MC/X86/BMI1-64.s`
- Purpose: 64-bit BMI1 encoding regression test.
- Important symbols/config: Extends to both 32-bit and 64-bit operand-size mnemonics (`andnl/andnq`, `bextrl/bextrq`, `blsil/blsiq`, `blsmskl/blsmskq`, `blsrl/blsrq`, `tzcntl`).
- Dependencies: x86-64 register-extension encoding, BMI1 opcode tables, FileCheck.
- Integration role: Verifies VEX/REX interactions with `%r13d` and `%r15`, and mixed width coverage within one file.
- Risks: `tzcnt` coverage is minimal and only register-register; no memory form shown. Only select registers are used.
- Study notes: Good example of how operand width changes VEX bytes more than opcode byte in BMI encodings.

## `sources/llvm-project/llvm/test/MC/X86/BMI2-32.s`
- Purpose: 32-bit BMI2 encoding test.
- Important symbols/config: Covers `bzhil`, `mulxl`, `pdepl`, `pextl`, `rorxl`, `sarxl`, `shlxl`, `shrxl`.
- Dependencies: MC BMI2 instruction definitions, imm8 handling for `rorxl`, VEX integer encodings.
- Integration role: Confirms assembler support for BMI2’s register-controlled shifts and data-deposit/extract ops across all common addressing forms.
- Risks: Immediate testing is narrow (`rorxl $0` only). No invalid operand-order cases or feature checks.
- Study notes: `mulxl`/`pdep`/`pext` are especially useful here because they stress nontrivial operand ordering in AT&T syntax.

## `sources/llvm-project/llvm/test/MC/X86/BMI2-64.s`
- Purpose: 64-bit BMI2 encoder regression suite.
- Important symbols/config: Adds 32-bit and 64-bit forms (`bzhi*`, `mulx*`, `pdep*`, `pext*`, `rorx*`, `sarx*`, `shlx*`, `shrx*`) with `%r13d/%r15`.
- Dependencies: x86-64 MC backend, high-register encoding, imm8 encoding for rotate forms.
- Integration role: Verifies width-specific encodings and extended-register VEX bits for BMI2 instructions.
- Risks: Like the 32-bit file, immediate coverage is only zero; no decode/round-trip assertions.
- Study notes: This file is a compact map of BMI2 width suffix behavior and how the same opcode families differ between 32-bit and 64-bit GPR forms.

## `sources/llvm-project/llvm/test/MC/X86/CET-32.s`
- Purpose: 32-bit encoding test for CET/shadow-stack and indirect-branch tracking instructions.
- Important symbols/config: Checks `clrssbsy`, `endbr64`, `endbr32`, `incsspd`, `rdsspd`, `rstorssp`, `saveprevssp`, `setssbsy`, `wrssd`, `wrussd`.
- Dependencies: MC support for CET opcodes, both memory and register forms, FileCheck.
- Integration role: Ensures assembler recognizes CET mnemonics and emits correct encodings for shadow-stack state ops and write-shadow-stack instructions.
- Risks: Not all CET instructions or privilege constraints are covered. `endbr64` appears in a 32-bit test intentionally as an encoding check, but runtime validity is outside scope.
- Study notes: Helpful for distinguishing plain vs user-shadow-stack write forms by opcode prefix (`0x66` on `wrussd`).

## `sources/llvm-project/llvm/test/MC/X86/CET-64.s`
- Purpose: 64-bit CET encoding regression test.
- Important symbols/config: Adds `incsspq`, `rdsspq`, `wrssq`, `wrussq` alongside 32-bit-width variants in x86-64 mode.
- Dependencies: x86-64 register-extension handling plus CET opcode tables.
- Integration role: Confirms 64-bit mode support for shadow-stack instructions, especially width-specific GPR targets and memory-store encodings.
- Risks: No semantic validation of CET mode restrictions; only encoding bytes are checked.
- Study notes: `%r13d` and `%r15` are used to exercise extension bits on both read and write shadow-stack operations.

## `sources/llvm-project/llvm/test/MC/X86/CLFLUSHOPT-32.s`
- Purpose: 32-bit encoding test for `clflushopt`.
- Important symbols/config: Single `RUN` pipeline, memory-only instruction, multiple 32-bit addressing forms.
- Dependencies: MC X86 cache-management instruction tables and FileCheck.
- Integration role: Regression guard for `0x66 0x0f 0xae /7` style encoding in i386 mode.
- Risks: Only legal memory forms are tested; no feature detection or invalid register-form checks.
- Study notes: This file is effectively a minimal addressing-matrix test for one mnemonic.

## `sources/llvm-project/llvm/test/MC/X86/CLFLUSHOPT-64.s`
- Purpose: 64-bit `clflushopt` encoding test.
- Important symbols/config: Uses absolute disp32, base, base+index, and signed disp8 forms in x86-64 mode.
- Dependencies: x86-64 addressing encoder and `clflushopt` opcode support.
- Integration role: Confirms 64-bit address-form lowering for this memory-only cache instruction.
- Risks: Very narrow scope; no high-register base/index coverage.
- Study notes: Good reference for disp8 `-64` handling on a simple non-VEX memory op.

## `sources/llvm-project/llvm/test/MC/X86/CLFSH-32.s`
- Purpose: 32-bit encoding test for legacy `clflush`.
- Important symbols/config: Same structure as `CLFLUSHOPT-32.s` but without operand-size prefix.
- Dependencies: X86 MC cache-flush instruction definitions, FileCheck.
- Integration role: Baseline regression test for the older `clflush` encoding and addressing forms.
- Risks: No decode checks, no feature gating, no register-invalid cases.
- Study notes: Useful side-by-side with `clflushopt` to see the only visible encoding difference is the `0x66` prefix.

## `sources/llvm-project/llvm/test/MC/X86/CLFSH-64.s`
- Purpose: 64-bit `clflush` encoding regression test.
- Important symbols/config: Covers core x86-64 memory addressing variants only.
- Dependencies: x86-64 address encoder, legacy `0f ae /7` support.
- Integration role: Ensures the 64-bit assembler path emits the same opcode with correct ModRM/SIB/displacement bytes.
- Risks: Minimal register variety; no RIP-relative form shown.
- Study notes: Simple file for separating address-form logic from instruction-specific complexity.

## `sources/llvm-project/llvm/test/MC/X86/CLWB-32.s`
- Purpose: 32-bit encoding test for `clwb`.
- Important symbols/config: Memory-only coverage across absolute, base, base+index, positive/negative large disp forms.
- Dependencies: MC support for the `clwb` opcode form (`66 0f ae /6` family), FileCheck.
- Integration role: Guards newer cache-writeback encoding in i386 mode.
- Risks: No invalid-form or feature checks; only encoding bytes.
- Study notes: Closely parallels `CET`’s `clrssbsy` addressing coverage because both are simple memory-only instruction tests.

## `sources/llvm-project/llvm/test/MC/X86/CLWB-64.s`
- Purpose: 64-bit `clwb` encoding test.
- Important symbols/config: Uses standard x86-64 memory forms with no register-only cases.
- Dependencies: x86-64 MC address encoding and `clwb` instruction definition.
- Integration role: Confirms 64-bit emission of `clwb` bytes and signed disp8 handling.
- Risks: Narrow register/address coverage; no RIP-relative case.
- Study notes: Another minimal address-matrix test, useful when isolating ModRM/SIB bugs.

## `sources/llvm-project/llvm/test/MC/X86/CLZERO-32.s`
- Purpose: Minimal i386 encoding regression for AMD `clzero`.
- Important symbols/config: Single mnemonic, single expected byte sequence `0x0f,0x01,0xfc`.
- Dependencies: MC mnemonic recognition and opcode emission only.
- Integration role: Smoke test ensuring the instruction is accepted and encoded.
- Risks: No operand/address coverage because the instruction is operand-less; no feature gating tested.
- Study notes: This is a pure mnemonic-to-bytes assertion.

## `sources/llvm-project/llvm/test/MC/X86/CLZERO-64.s`
- Purpose: 64-bit smoke test for `clzero`.
- Important symbols/config: Same single encoding assertion as the 32-bit file, under x86_64 triple.
- Dependencies: x86-64 MC parser/encoder path.
- Integration role: Confirms mode-independent emission for an operand-less instruction.
- Risks: Extremely small; only presence/encoding is tested.
- Study notes: Useful for confirming the instruction is not accidentally mode-restricted in the assembler.

## `sources/llvm-project/llvm/test/MC/X86/F16C-32.s`
- Purpose: 32-bit encoding test for F16C conversion instructions.
- Important symbols/config: Covers `vcvtph2ps` and `vcvtps2ph`, both XMM and YMM forms, with imm8 rounding control on `vcvtps2ph`.
- Dependencies: AVX/F16C VEX encoding, register-width handling, imm8 emission, FileCheck.
- Integration role: Validates source/destination width interactions, memory vs register sources, and store-to-memory/register destinations for half-float conversion.
- Risks: Immediate coverage is only `$0`; no alternate rounding values. No decode or semantic-width tests beyond exact bytes.
- Study notes: This file clearly shows the asymmetry: `vcvtph2ps` reads half precision into XMM/YMM, while `vcvtps2ph` writes packed half precision and always carries an imm8.

## `sources/llvm-project/llvm/test/MC/X86/F16C-64.s`
- Purpose: Intended to be a 64-bit F16C test by filename, but the visible contents are a duplicate 32-bit setup.
- Important symbols/config: `RUN` line still uses `-triple i386-unknown-unknown`; operands use `%edx/%eax`, and content matches the 32-bit addressing style.
- Dependencies: Same as the 32-bit F16C test, as written.
- Integration role: As visible, this does not exercise any x86-64-specific encoding path.
- Risks: Concrete test-quality issue: filename says `-64`, but visible config and operands are 32-bit, so 64-bit coverage is likely missing or mislabeled.
- Study notes: This is the strongest visible anomaly in the set and worth checking first when auditing MC test completeness.

## `sources/llvm-project/llvm/test/MC/X86/FMA-32.s`
- Purpose: Large 32-bit AVX/FMA encoding regression matrix.
- Important symbols/config: Uses `llvm-mc`+`FileCheck` to validate many FMA families: `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`, `vfmaddsub*`, `vfmsubadd*`, across `132/213/231` operand-order variants, `pd/ps/sd/ss`, and XMM/YMM widths where applicable.
- Dependencies: X86 MC VEX/FMA instruction tables, AT&T operand-order parsing, scalar/vector width handling, memory addressing encoder.
- Integration role: This is a broad regression net for the X86 assembler’s FMA opcode selection and operand-order-sensitive encoding, especially important because `132/213/231` forms differ only by opcode map choice.
- Risks: Coverage is wide but still encoding-only. Immediate-free instruction space means most risk is operand-order confusion; this file helps, but no invalid-form or parser ambiguity tests are shown.
- Study notes: The file is best read as an opcode matrix: mnemonic family, order suffix, element type, width, and addressing mode. It is a strong reference for how LLVM’s MC layer distinguishes nearly identical FMA spellings by exact opcode bytes.
