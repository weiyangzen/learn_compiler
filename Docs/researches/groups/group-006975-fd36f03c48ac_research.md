## `sources/llvm-project/llvm/test/MC/X86/avx5124fmaps-att.s`
- Purpose: MC regression for AVX-512 4FMAPS AT&T syntax encoding and diagnostic behavior.
- Key coverage: `v4fmaddps`, `v4fmaddss`, `v4fnmaddps`, `v4fnmaddss`; plain, `{k1}`, and `{k1} {z}` forms; memory source only.
- Important configuration: `llvm-mc -triple x86_64-unknown-unknown --show-encoding`; separate `stderr` capture verified with `CHECK-STDERR`.
- Notable behavior: last block checks warnings when the second source register is not the canonical start of the implicit 4-register source group, while still accepting and encoding the instruction.
- Integration role: locks down both EVEX byte emission and assembler UX for grouped-register AVX-512 instructions.
- Risks/study notes: very sensitive to wording of warnings and printer formatting; useful file for understanding LLVM’s handling of implicit register bundles in X86 MC.

## `sources/llvm-project/llvm/test/MC/X86/avx5124vnniw-att.s`
- Purpose: validates AVX-512 4VNNIW AT&T syntax assembly for pairwise dot-product word ops.
- Key coverage: `vp4dpwssd` and `vp4dpwssds`, each in unmasked, masked, and masked-zeroing forms.
- Important configuration: single `llvm-mc` pipe into `FileCheck` on `x86_64-unknown-unknown`.
- Dependencies: relies on X86 MC EVEX encoder/printer and FileCheck exact byte matching.
- Integration role: small focused regression file ensuring these rare opcodes stay wired into assembler emission.
- Risks/study notes: narrower than the 4FMAPS test because it does not probe diagnostics or non-canonical register-group inputs.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-att.s`
- Purpose: 32-bit AT&T syntax coverage for AVX-512 BF16 base instructions.
- Key coverage: `vcvtne2ps2bf16`, `vcvtneps2bf16`, `vdpbf16ps`; register, memory, masking, zeroing, broadcast, and displacement-boundary forms.
- Important configuration: `-triple i686-unknown-unknown`; address-size details use 32-bit bases/indexes like `%esp,%esi,8`.
- Notable symbols/config: broadcast qualifiers such as `{1to16}` and displacement edge cases like `8128/-8192` and `508/-512`.
- Integration role: proves that BF16 EVEX encodings work under 32-bit addressing, not just x86_64.
- Risks/study notes: this is mostly an encoding matrix; easy to miss semantic gaps because there are no negative tests or diagnostics.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-32-intel.s`
- Purpose: Intel-syntax mirror of the 32-bit BF16 encoding coverage.
- Key coverage: same instruction family as the AT&T variant, but with Intel operand order and memory spellings like `zmmword ptr [...]` and `dword ptr [...] {1to16}`.
- Important configuration: `-x86-asm-syntax=intel -output-asm-variant=1` on `i686-unknown-unknown`.
- Dependencies: tests the same encoder paths plus Intel parser/printer normalization.
- Integration role: guards against syntax-specific regressions where AT&T still works but Intel parsing or pretty-printing drifts.
- Risks/study notes: compare directly with the AT&T file to study operand-order inversion and broadcast spelling differences.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-att.s`
- Purpose: 64-bit AT&T syntax BF16 base-instruction regression suite.
- Key coverage: same BF16 trio as the 32-bit file, but with high registers (`%zmm28`..`%zmm30`) and 64-bit addressing/bases.
- Important configuration: `x86_64-unknown-unknown`; exercises EVEX register-extension bits and 64-bit SIB encodings.
- Notable cases: broadcasts `{1to16}`, masked-zeroing, large displacements, and nontrivial base/index combos like `(%rbp,%r14,8)`.
- Integration role: ensures BF16 support remains correct when both high vector registers and 64-bit address forms are involved.
- Risks/study notes: good file for studying how EVEX prefix bytes change with extended register numbers.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit BF16 base instructions.
- Key coverage: same opcode matrix as the AT&T 64-bit file with Intel operand order and memory types.
- Important configuration: Intel parser/printer enabled with `-output-asm-variant=1`.
- Dependencies: X86 MC Intel syntax frontend, EVEX encoder, FileCheck.
- Integration role: completes syntax parity for BF16 base instructions in 64-bit mode.
- Risks/study notes: especially useful for verifying that high-register numbering and `ptr` annotations survive round-trip printing.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-att.s`
- Purpose: 32-bit AT&T syntax coverage for AVX-512 BF16 VL forms on `xmm`/`ymm`.
- Key coverage: `vcvtne2ps2bf16` for `xmm` and `ymm`, `vcvtneps2bf16`/alias printer forms (`vcvtneps2bf16x`, `...y` in checks), and `vdpbf16ps`.
- Important configuration: `i686` triple; broadcast widths scale with vector length (`{1to4}`, `{1to8}`).
- Notable behavior: printer differentiates some memory forms with `...x`/`...y` mnemonics to reflect VL source width.
- Integration role: verifies VL subsets and narrowing conversions separate from full `zmm` BF16 forms.
- Risks/study notes: this file is denser than the base BF16 files because vector length alters both accepted syntax and broadcast semantics.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-32-intel.s`
- Purpose: Intel-syntax mirror for 32-bit BF16 VL instructions.
- Key coverage: same VL instruction matrix with Intel operand order, `xmmword`/`ymmword`/`dword ptr` forms, masking, zeroing, and broadcast.
- Important configuration: Intel syntax plus `i686` addressing.
- Dependencies: same encoder paths as the AT&T variant, with added Intel parser/printer coverage.
- Integration role: prevents VL BF16 regressions that affect only Intel syntax.
- Risks/study notes: useful side-by-side with the AT&T file to understand how LLVM prints the same EVEX VL semantics in both syntaxes.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-att.s`
- Purpose: 64-bit AT&T syntax tests for BF16 VL instructions.
- Key coverage: `xmm` and `ymm` forms of `vcvtne2ps2bf16`, `vcvtneps2bf16`, and `vdpbf16ps`, including masking, zeroing, and broadcasts.
- Important configuration: `x86_64` triple; uses high registers and 64-bit addressing to exercise EVEX extension bits with VL encodings.
- Notable cases: `vcvtneps2bf16x`/`y` printer aliases for memory-source width distinctions.
- Integration role: combines VL semantics with 64-bit register/address expansion, which is a common source of encoding mistakes.
- Risks/study notes: boundary displacements and high-register usage make this a better EVEX study reference than the 32-bit VL file.

## `sources/llvm-project/llvm/test/MC/X86/avx512_bf16_vl-64-intel.s`
- Purpose: Intel-syntax counterpart for 64-bit BF16 VL coverage.
- Key coverage: same `xmm`/`ymm` BF16 VL matrix, with Intel memory spellings and operand ordering.
- Important configuration: Intel parser/printer on `x86_64`.
- Dependencies: X86 MC Intel syntax frontend, EVEX encoder, FileCheck.
- Integration role: final syntax-mode leg of BF16 VL regression coverage.
- Risks/study notes: strongest value is parity checking; the substantive instruction space is already defined by the AT&T twin.

## `sources/llvm-project/llvm/test/MC/X86/avx512bitalg-att.s`
- Purpose: AT&T syntax regression for AVX-512 BITALG instructions.
- Key coverage: `vpopcntb`, `vpopcntw`, and `vpshufbitqmb`; register and memory forms, masking, and large positive/negative displacements.
- Important configuration: simple `llvm-mc -triple x86_64 -show-encoding`.
- Notable symbols: `vpshufbitqmb` writes to a mask register destination, so the file also checks mixed vector/mask operand formatting.
- Integration role: locks down EVEX encodings for BITALG and mask-producing operations in AT&T syntax.
- Risks/study notes: concentrated on encoding breadth rather than feature interactions; displacement edge cases are the most important regression traps here.

## `sources/llvm-project/llvm/test/MC/X86/avx512bitalg-intel.s`
- Purpose: Intel-syntax mirror for AVX-512 BITALG MC tests.
- Key coverage: same `vpopcntb/w` and `vpshufbitqmb` space, with Intel operand order and `zmmword ptr` memory syntax.
- Important configuration: Intel syntax enabled and printed variant fixed with `-output-asm-variant=1`.
- Dependencies: same encoder plus Intel parser/printer normalization.
- Integration role: ensures BITALG instructions are consistently supported across both assembly dialects.
- Risks/study notes: the useful comparison point is mask-destination syntax for `vpshufbitqmb`, which differs more visibly between dialects than the popcount ops.

## `sources/llvm-project/llvm/test/MC/X86/avx512bw-64-att.s`
- Purpose: large 64-bit AT&T syntax conformance suite for AVX-512BW instructions and related mask-register operations.
- Key coverage: extensive matrix across arithmetic, comparisons, packs/unpacks, shuffles, broadcasts, permutes, moves, narrowing/widening conversions, insert/extract ops, saturating arithmetic, mask ALU ops (`kand*`, `kxor*`, `kmov*`, `ktest*`, etc.), and immediate forms.
- Important configuration: `x86_64-unknown-unknown --show-encoding`; uses many high registers and deliberate displacement limits to stress EVEX prefix, SIB, and disp8-scaling behavior.
- Notable behavior/config: tests masking and `{z}`, memory broadcast forms like `{1to16}`, high GPR/mask register moves, and a few mnemonic aliases with suffix `.s` on `vmovdqu8/16`.
- Integration role: this is a broad ABI/tooling-relevant regression bed for the X86 MC layer, covering both vector instruction encoding and mask-register instruction encoding in 64-bit mode.
- Risks/study notes: extremely brittle by design; failures can come from encoder changes, disassembler pretty-print changes, alias policy shifts, or disp8-scaling logic. Best studied as a catalog of EVEX edge cases rather than as a coherent algorithmic program.

## `sources/llvm-project/llvm/test/MC/X86/avx512bw-att.s`
- Purpose: AT&T syntax coverage for a narrower AVX-512BW subset centered on blend/test/mask-conversion instructions.
- Key coverage: `vpblendmb`, `vpblendmw`, `vptestmb/w`, `vptestnmb/w`, `vpmovb2m`, `vpmovw2m`, `vpmovm2b`, `vpmovm2w`.
- Important configuration: `x86_64-unknown-unknown --show-encoding`; includes masking and zeroing where applicable plus displacement boundary cases.
- Notable behavior: explicitly checks operand-order normalization by accepting `{z} {%k5}` and expecting canonical print order `{%k5} {z}`.
- Integration role: focused regression for mask/vector interaction semantics inside AVX-512BW, complementing the much broader `avx512bw-64-att.s`.
- Risks/study notes: high signal for parser/printer normalization and mask-destination behavior; lower instruction breadth than the 64-bit mega-test but cleaner for targeted debugging.
