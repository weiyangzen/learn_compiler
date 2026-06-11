## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-lig.s`
- Purpose: exhaustive positive parser/encoder coverage for EVEX `LIG` scalar FP/int conversion instructions in GAS i386 mode, including AT&T and Intel syntax in one file.
- Important symbols/config: `_start`; mid-file `.intel_syntax noprefix`; extensive use of `{k7}` masking, `{z}` zeroing, `{sae}` and `{rn/ru/rd/rz-sae}` rounding controls, EVEX FP16 forms near the end, and displacement edge cases labeled `Disp8`.
- Dependencies/integration: exercises GAS EVEX operand parsing, opcode tables, compressed-disp8 scaling, masking/rounding grammar, alias mnemonics (`vcmpeqsd` vs named predicate forms), and dual-syntax support. It is a high-volume regression input for the assembler testsuite.
- Risks/study notes: coverage is breadth-heavy but hard to audit manually; duplicated pattern blocks can hide omissions or copy/paste errors. Good file to study EVEX scalar syntax families, especially compare predicates and disp8 boundary behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-no-scale.s`
- Purpose: checks EVEX memory operands that omit an explicit scale and validates special index-register handling for `riz/eiz` and absolute/PC-relative forms.
- Important symbols/config: `.allow_index_reg`, `.struct`, `inc %eax`, `.equiv is_64bit, . > 1`, conditional `.if is_64bit` / `.if !is_64bit`, and `addr16`.
- Dependencies/integration: targets GAS expression evaluation plus address parser behavior across 32-bit and 64-bit assembly states using the same source.
- Risks/study notes: the `is_64bit` trick is compact but non-obvious; the test is narrow and focused on addressing syntax rather than EVEX opcode variety.

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-only.s`
- Purpose: verifies that some instructions with memory operands do not require an explicit `{evex}` prefix even when encoded as EVEX.
- Important symbols/config: `_start`; only a small set of shift instructions (`vpsrlw`, `vpsraw`, `vpsllw`, `vpsrad`, `vpsraq`, `vpsrldq`, `vpslldq`, `vpsrld`, `vpslld`, `vpsrlq`, `vpsllq`) in AT&T syntax.
- Dependencies/integration: exercises instruction-selection policy in GAS, especially EVEX-vs-legacy/VEX choice when memory operands are present.
- Risks/study notes: concise but intentionally narrow; it tests acceptance, not the full matrix of register widths or masking features.

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex-wig.s`
- Purpose: positive coverage for EVEX `WIG` instructions and related EVEX-only scalar move/conversion/extend forms.
- Important symbols/config: explicit `{evex}` on legacy-looking forms, unprefixed unsigned conversion instructions (`vcvt*usi`, `vcvtusi2*`), masked `vmovss/vmovsd/vmovsh`, sign/zero-extending `vpmovsx*`/`vpmovzx*`, and a late `.intel_syntax noprefix` switch.
- Dependencies/integration: stresses GAS opcode table distinctions between WIG/W0/W1, EVEX-forced encodings, mask parsing, compressed displacement boundaries, and AVX-512 register-size legality.
- Risks/study notes: mixed semantic families in one file make it dense; useful for studying where EVEX is mandatory, optional, or forced for older mnemonics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/evex.s`
- Purpose: low-level EVEX encoding test using `.insn` and raw `.byte` sequences rather than only named mnemonics.
- Important symbols/config: `_start`; `.insn EVEX.LIG.F3/F2.0F.W{0,1}` forms, explicit `{rd-sae}`, and two raw `.byte` encodings embedded for direct comparison.
- Dependencies/integration: validates generic `.insn` EVEX descriptor parsing and emission, independent of mnemonic aliases. This is closer to encoder ABI than normal mnemonic tests.
- Risks/study notes: coverage is small but high-value; if mnemonic tables regress, this file can still isolate lower-level `.insn` behavior.

## `sources/binutils-gdb/gas/testsuite/gas/i386/f16c.s`
- Purpose: tests F16C half-precision conversion mnemonics in both AT&T and Intel syntax.
- Important symbols/config: label `foo`; `vcvtph2ps` and `vcvtps2ph` with register and memory operands; Intel syntax accepts both explicit `PTR` sizes and bare `[ecx]`.
- Dependencies/integration: exercises operand-size inference, immediate rounding operand parsing, and syntax normalization for F16C instructions.
- Risks/study notes: small, focused file; good baseline for how GAS handles ambiguous Intel memory forms when opcode semantics imply width.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fence-as-lock-add.s`
- Purpose: minimal acceptance test for the standalone fence mnemonics `lfence`, `mfence`, and `sfence`.
- Important symbols/config: global `main` with only three instructions.
- Dependencies/integration: basic i386 instruction table coverage; useful as a smoke test that these opcodes remain recognized.
- Risks/study notes: almost no structural coverage beyond parse/emit; naming suggests historical interaction with lock/fence handling, but only the visible mnemonics are tested here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/float.s`
- Purpose: broad x87 instruction-syntax coverage for arithmetic and compare mnemonics, including implicit/explicit stack operands and memory suffix variants.
- Important symbols/config: `.psize 0`; many x87 forms like `fadd`, `fsubr`, `fmulp`, `fucompp`, `fcomi`, and a final `.p2align 4,0`.
- Dependencies/integration: exercises GAS x87 mnemonic aliasing, suffix interpretation (`s/l` integer vs float memory forms), and stack-register operand ordering.
- Risks/study notes: good for parser coverage, but it does not show expected diagnostics here; some x87 mnemonics are historically ambiguous, so this file is useful for studying accepted canonical spellings.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma-scalar.s`
- Purpose: tests AVX scalar FMA3 mnemonics for `sd` and `ss` forms in AT&T and Intel syntax.
- Important symbols/config: `_start`; complete 132/213/231 permutation coverage across `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`; Intel syntax accepts explicit `PTR` and bare memory operands.
- Dependencies/integration: stresses operand-order parsing, scalar memory width selection, and FMA3 permutation-specific opcode selection.
- Risks/study notes: dense but regular; best read as an operand-order matrix rather than instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma.s`
- Purpose: large positive coverage file for packed and scalar FMA3 instruction families across YMM/XMM widths and both syntaxes.
- Important symbols/config: `_start`; includes packed `pd/ps`, alternating add/sub forms, scalar `sd/ss`, and Intel syntax with explicit/bare memory references. Some register destinations intentionally vary (`%xmm7`) to broaden ModRM coverage.
- Dependencies/integration: major regression input for AVX/FMA opcode tables, operand ordering, vector width legality, and syntax parity.
- Risks/study notes: very repetitive; ideal for studying family structure, but omissions are hard to spot without comparing the 132/213/231 grids systematically.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma4.s`
- Purpose: tests AMD FMA4 four-operand encodings, including packed and scalar variants with register and memory operands.
- Important symbols/config: `_start`; four explicit operands in AT&T syntax, both 256-bit and 128-bit cases, plus a few nontrivial indexed memory examples.
- Dependencies/integration: exercises the distinct FMA4 parser/encoder path, which differs materially from FMA3’s destructive-destination model.
- Risks/study notes: no Intel-syntax half here; useful for distinguishing FMA4 operand semantics from FMA3 when reading GAS instruction tables.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fp.s`
- Purpose: data-directive coverage for floating-point literal parsing and binary layout across multiple formats.
- Important symbols/config: `.tfloat`, `.double`, `.float`, `.single`, `.ds.x`, `.dc.x`, `.dcb.x`, `.hfloat`, `.bfloat16`, many `.p2align` fillers, very small/very large decimal literals, extremely long mantissa input, and symbolic literals like `Inf`, `NaN`, `QNaN`, `SNaN` with signs.
- Dependencies/integration: targets GAS numeric-literal parser, constant folding, special FP token handling, and object-data emission for several FP storage formats.
- Risks/study notes: high-value regression file because literal parsing bugs are subtle. It is about assembler data encoding, not instruction semantics.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fpu-bad.s`
- Purpose: negative/edge test for `.insn` with an x87 opcode form.
- Important symbols/config: label `start`; single `.insn 0xdd/6, %st(0)`.
- Dependencies/integration: exercises generic instruction-construction handling for FPU opcodes, likely where diagnostics or operand validation matter.
- Risks/study notes: with no expected output visible, the exact intended pass/fail behavior is external to this prompt; the source itself is a minimal reproducer.

## `sources/binutils-gdb/gas/testsuite/gas/i386/fpu.s`
- Purpose: architecture-gating test for old x87 environment instructions.
- Important symbols/config: `.intel_syntax noprefix`, `.arch generic32`, then `.arch .287`, `.arch .no287`, `.arch .387`; mnemonics `fneni` and `fnsetpm`.
- Dependencies/integration: checks that GAS honors `.arch` state changes and enables/disables legacy FPU instructions appropriately.
- Risks/study notes: compact but semantically important; useful for understanding that parser legality can depend on current architecture mode, not just syntax.

## `sources/binutils-gdb/gas/testsuite/gas/i386/general.s`
- Purpose: catch-all parser/encoder regression file for classic i386 instructions, prefixes, addressing modes, code16/code32 mode switches, x87 oddities, and implicit operand behavior.
- Important symbols/config: `.psize 0`; many local labels; `.code16`, `.code16gcc`, `.code32`; segment overrides; far jumps/calls; I/O instructions; x87 instructions marked by comments as warning-prone; branch and stack-operation defaults under `code16gcc`; alignment at end.
- Dependencies/integration: broad dependency on nearly every part of GAS i386 parsing: reloc expressions, address-size/operand-size defaults, far control transfers, suffix inference, segment-register moves, and instruction legality under mode changes.
- Risks/study notes: this is a dense compatibility corpus. The comments are important because they document intended warning/legality distinctions even though expected diagnostics are not shown here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/gfni.s`
- Purpose: tests GFNI instruction parsing in AT&T and Intel syntax.
- Important symbols/config: `_start`; `gf2p8mulb`, `gf2p8affineqb`, `gf2p8affineinvqb`; immediate forms use both hex and decimal literals; displacement example at `2032(%edx)`.
- Dependencies/integration: exercises newer opcode-table entries plus immediate-operand ordering in both syntax dialects.
- Risks/study notes: coverage is intentionally small; enough to validate recognition and operand ordering, not the full width/EVEX/VEX space.

## `sources/binutils-gdb/gas/testsuite/gas/i386/gmi.s`
- Purpose: smoke test for Zhaoxin GMI mnemonics.
- Important symbols/config: label `foo`; instructions `sm2`, `sm3`, `sm4`; aligned with `.p2align 4,0`.
- Dependencies/integration: ensures assembler opcode tables recognize these vendor-specific instructions.
- Risks/study notes: extremely narrow acceptance test; no operand or mode variation.

## `sources/binutils-gdb/gas/testsuite/gas/i386/got.s`
- Purpose: relocation-syntax coverage for `@GOT` expressions in instructions and memory operands, in both AT&T and Intel syntax.
- Important symbols/config: `_start`; immediate, memory, arithmetic, call/jump indirect, `lsll`, `bndcn`, `movlps`, and Intel `offset foo@got`.
- Dependencies/integration: exercises relocation parsing, operand-class restrictions, and how GOT relocations interact with instruction encodings.
- Risks/study notes: useful for ABI/tooling study because reloc syntax affects object semantics, not just parsing. No expected relocation records are shown here.

## `sources/binutils-gdb/gas/testsuite/gas/i386/gotpc.s`
- Purpose: tests `_GLOBAL_OFFSET_TABLE_` and `@GOTOFF` expressions in arithmetic, loads/stores, data emission, and Intel syntax.
- Important symbols/config: label `test`; repeated `_GLOBAL_OFFSET_TABLE_+[.-test]` expressions, `%gs:` variants, `.long` data references, and a final Intel `OFFSET FLAT:_GLOBAL_OFFSET_TABLE_`.
- Dependencies/integration: stresses PIC/GOT expression parsing, section-relative arithmetic, relocation selection, and segment-override coexistence.
- Risks/study notes: expression-heavy rather than instruction-heavy; good file for studying how GAS accepts linker-oriented symbolic arithmetic in multiple contexts.

## `sources/binutils-gdb/gas/testsuite/gas/i386/gotx.s`
- Purpose: minimal GOT-indirect branch test.
- Important symbols/config: global `_start`; single `jmp *_start@GOT(%ebx)`.
- Dependencies/integration: validates a specific GOT relocation form in an indirect jump operand.
- Risks/study notes: tiny but targeted; likely intended as a regression for one relocation/operand combination.

## `sources/binutils-gdb/gas/testsuite/gas/i386/hle.s`
- Purpose: exhaustive syntax coverage for Hardware Lock Elision prefixes `xacquire` and `xrelease` on many lockable instructions, in both AT&T and Intel syntax.
- Important symbols/config: `_start`; repeated prefix-order variants (`xacquire lock`, `lock xacquire`), explicit raw-prefix equivalents via `.byte 0xf0/.byte 0xf2/.byte 0xf3`, and many instruction classes: arithmetic, bit test, `cmpxchg`, `xadd`, `xchg`, inc/dec/not/neg, `cmpxchg8b`.
- Dependencies/integration: heavy exercise of prefix parsing/canonicalization, instruction admissibility under lock/HLE, memory-operand checks, and syntax parity.
- Risks/study notes: one of the highest combinatorial files here. It is valuable because HLE bugs often arise from prefix ordering and instruction eligibility rather than operand encoding itself.
