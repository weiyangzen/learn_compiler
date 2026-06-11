## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mla.s`
Positive MC regression for FP8 SME2 `fmlal` and `fmlall` encodings, covering scalar, indexed-lane, `vgx2`, and `vgx4` tuple forms with both explicit and implicit `vgx` syntax. Key configuration is `-mattr=+sme-f8f16,+sme-f8f32`; checks validate canonical printed operands, exact byte encodings, feature-gated failures, `<unknown>` disassembly when features are disabled, and encode/disassemble round trips. Integration-wise this guards assembler, disassembler, and operand canonicalization; the main risk is brittleness to pretty-print changes or operand alias rewrites, especially around tuple ranges and omitted `vgx2`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa-diagnostics.s`
Negative parser/semantic coverage for FP8 SME2 `fmopa`, focused on restricted predicates, legal ZA tile indices, and matching source element widths. The only dependency is `llvm-mc` with `+sme-f8f16,+sme-f8f32`, and the exact `FileCheck` strings make diagnostic wording part of the contract. Integration role is early validation of operand-class checks before encoding; study note: `.h` targets accept only `za0.h`/`za1.h` style matrix operands and `p0..p7/m`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/mopa.s`
Positive encoding test for FP8 SME2 `fmopa` in half-accumulate (`za*.h`) and single-accumulate (`za*.s`) forms. Important symbols are the two feature gates, `CHECK-INST`/`CHECK-ENCODING`/`CHECK-UNKNOWN`, and the split between `sme-f8f16` and `sme-f8f32` requirements. It integrates the AArch64 MC encoder/decoder for FP8 matrix outer-product instructions; risk is mostly feature-bit drift or canonicalization drift in ZA tile printing.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt-diagnostics.s`
Negative coverage for `movt` under `+sme-lutv2`, checking that only `zt0` is accepted as the lookup-table register and that the `mul vl` indexed form only permits immediates `0..3`. This is parser-heavy: invalid bracket syntax, bad `mul` spelling, and bad immediate ranges are all expected to fail with stable text. It protects table-register syntax and immediate parsing more than encoding logic; study note: this file documents the accepted surface syntax for `zt0[...]`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SME2/movt.s`
Positive MC test for SME LUT v2 `movt`, covering plain `movt zt0, zN` and indexed `zt0[idx, mul vl]` forms. Key config is `-mattr=+sme-lutv2` for assembly and `+sme2,+sme2p1,+sme-lutv2` for round-trip disassembly, showing this instruction sits at the intersection of LUT and newer SME feature plumbing. Integration role is to verify encoding bytes plus unknown-disassembly behavior when the feature is removed; risk is subtle feature implication changes.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax-diagnostics.s`
Negative tests for SVE2/SME2 `famin` and `famax`, mainly enforcing `p0..p7/m`, matching vector element widths, valid Z register numbers, and `movprfx` compatibility rules. The dual RUN lines with `+sve2,+faminmax` and `+sme2,+faminmax` confirm the same diagnostics through both feature entry points. This file integrates parser, operand validation, and movprfx hazard checking; risk is diagnostic churn because every error message is line-locked.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/faminmax.s`
Positive encode/decode coverage for `famin` and `famax` across `.h/.s/.d` forms, with explicit `movprfx`-compatible sequences. Important config is `+faminmax` combined with either `+sve2` or `+sme2`, and the tests verify both feature gating and exact encodings. Integration role is MC regression for new arithmetic opcodes plus movprfx sequencing rules; study note: `p?/m` is canonical here, not `p?/z`.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt-diagnostics.s`
Negative coverage for FP8 conversion instructions `f1cvt`, `f2cvt`, `bf1cvt`, `bf2cvt`, and their `*lt` variants. The file establishes the legal width pattern `z?.h <- z?.b` and rejects bad widths and out-of-range Z registers under both `+sve2,+fp8` and `+sme2,+fp8`. Integration role is operand typing for the unary conversion family; study note: the diagnostics clearly separate width mismatches from generic operand failures.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvt.s`
Positive encoding matrix for the unary FP8 conversion family and their `*lt` variants, using source/destination register extremes to exercise operand bitfields. Important config is `+sve2,+fp8` or `+sme2,+fp8`, plus round-trip checks and `<unknown>` output when the feature is absent. This integrates encoder/decoder coverage for several closely related opcodes; the risk is mostly opcode-field mixups between `f1/f2` and `bf1/bf2` variants.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn-diagnostics.s`
Negative tests for narrowing FP8 pair-list instructions `fcvtn`, `fcvtnb`, `bfcvtn`, and `fcvtnt`. The critical symbols are the vector-list shape rules: exactly two consecutive SVE vectors, first register even, matching element types, and legal destination width. Integration role is operand-list validation rather than encoding; study note: the file distinguishes generic “invalid operand” from the more specific vector-list structural errors.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fcvtn.s`
Positive regression for pair-list narrowing instructions from `{zN.h,zN+1.h}` or `{zN.s,zN+1.s}` into `z?.b`. The test covers all four opcodes and uses `z0/z1` and `z30/z31` pairs to exercise both low and high even-start register cases. It integrates MC encoding/decoding of list operands and feature gating; risk is tuple-list canonicalization or even-register constraint regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot-diagnostics.s`
Negative tests for FP8 dot-product forms `fdot` under `+ssve-fp8dot2,+ssve-fp8dot4`. It enforces legal indexed-register ranges, lane bounds (`0..7` for `.h`, `0..3` for `.s`), and correct element widths. This protects operand typing and lane validation more than backend codegen; study note: the indexed form encodes an extra constraint on which Z registers can carry the lane specifier.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fdot.s`
Positive encoding coverage for FP8 `fdot` in both dot2 (`z?.h`) and dot4 (`z?.s`) families, each with indexed-lane and whole-group forms plus `movprfx` compatibility examples. Important configuration splits architectural spelling (`ssve-fp8dot*`) from objdump spelling (`sve2,+fp8dot*`), which is useful when tracing feature aliases. Integration role is assembler/disassembler coverage for both opcode families; risk is feature-name mismatch or indexed/group opcode swaps.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal-diagnostics.s`
Negative parser coverage for `fmlalb` and `fmlalt` under `+ssve-fp8fma`. It checks indexed-register range limits, lane bounds `0..15`, required `.h <- .b,.b` typing, and the special rejection after predicated `movprfx`. Integration role is validating that the fused-multiply-accumulate family obeys both operand rules and movprfx hazard policy; study note: the indexed and grouped spellings share the same width rules.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlal.s`
Positive tests for `fmlalb` and `fmlalt` in indexed and grouped forms, with exact encodings and `movprfx`-legal sequences. The configuration uses `+ssve-fp8fma` for assembly and `+sve2,+fp8fma` for disassembly, documenting the accepted feature aliases. Integration role is MC regression for the half-accumulate FP8 FMA family; risk is conflating bottom/top variants in opcode selection.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall-diagnostics.s`
Negative coverage for the widened FP8 FMA quartet `fmlallbb/bt/tb/tt`, enforcing lane range `0..15`, valid indexed-register use, `.s <- .b,.b` typing, and predicated-`movprfx` rejection. The file is mostly semantic validation with stable diagnostic text. Integration role is to keep the four quadrant variants distinct and correctly typed; study note: all four share the same accumulator width and lane rules.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/fmlall.s`
Positive encoding suite for all four widened FP8 FMA variants, each in indexed and whole-group forms and with `movprfx` examples. The important pattern is that only a few opcode bits distinguish `bb/bt/tb/tt`, so the register/encoding cross-product is valuable regression coverage. Integration role is assembler/disassembler verification for the full widened family; main risk is opcode aliasing across quadrant variants.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2-diagnostics.s`
Negative tests for `luti2` under `+sve2,+lut`, focused on lane ranges (`0..3` for `.b`, `0..7` for `.h`) and element-width consistency between destination, table list, and selector register. This is a good surface-syntax specification for the one-register table form `{zN.<ty>}`. Integration role is operand validation for LUT instructions; risk is mostly inconsistent lane diagnostics between byte and halfword modes.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti2.s`
Positive encoding test for `luti2` with `.b` and `.h` destinations and selector lanes at low and high ends. Key configuration is `+lut` with either `+sve2` or `+sme2`, reflecting that the LUT feature is shared across both instruction spaces. It integrates encoder/decoder coverage for table lookup syntax and selector-lane packing; study note: the single-register list is still printed canonically with braces.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4-diagnostics.s`
Negative parser coverage for `luti4`, checking lane bounds for both one-register and two-register table-list forms, rejecting non-consecutive lists, and enforcing type consistency. The file documents the narrower lane ranges for `.b` (`0..1`) versus `.h` (`0..3`). Integration role is list-shape and width validation; risk is that list canonicalization changes can unintentionally relax or overconstrain accepted syntax.

## `sources/llvm-project/llvm/test/MC/AArch64/FP8_SVE2/luti4.s`
Positive coverage for `luti4` in byte mode with single-register tables and halfword mode with both single-register and consecutive two-register tables. The encoding cases intentionally hit wraparound-style printing like `{z31.h, z0.h}` to exercise list normalization. Integration role is MC regression for LUT4 operand encodings and canonical disassembly; risk is pretty-printer drift for consecutive lists.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/abi-note.s`
This verifies that the `aarch64_lfi` triple auto-emits an ELF note section `.note.LFI.ABI.aarch64` with the expected name/desc payload and COMDAT-style section flags. Dependencies are `llvm-mc`, `llvm-readelf`, and exact textual/section-header checks. Integration role is ABI metadata plumbing rather than instruction encoding; risk is ELF note layout churn, since exact word counts and alignment bytes are asserted.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/branch.s`
LFI control-flow rewrite test showing that indirect `br`, `blr`, and `ret x0` are rewritten through reserved registers (`x27` base, `x28` scratch), while direct `b` and plain `ret` remain unchanged. This documents the code-injection pattern `add x28, x27, wN, uxtw` before the branch. Integration role is assembler-side sandboxing instrumentation for the `aarch64_lfi` triple; main risk is accidental rewrite omissions or scratch-register policy changes.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/reserved.s`
Negative LFI test asserting that reserved registers `x27`, `x28`, and `x25` cannot be modified directly or indirectly via loads, arithmetic, paired loads, or writeback addressing. The exact diagnostics make the reserved-register policy part of the user-visible assembler contract. Integration role is safety enforcement for the LFI ABI; study note: writeback on an address base counts as modifying the reserved register.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/return.s`
Positive LFI rewrite coverage for return-address sanitization: whenever `x30` is set by data movement or loads before `ret`, the assembler injects `add x30, x27, w30, uxtw` immediately before returning. This captures the interaction between return-address materialization and LFI sandbox base masking. Integration role is post-parse instruction rewriting on `aarch64_lfi`; risk is missing some producer patterns of `x30`.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/sys.s`
This file shows how `svc #0` is lowered under LFI into a callout sequence using `x26` and memory at `[x27, #-8]`, then repairs `x30` afterward. It is a compact regression for system-call interposition rather than raw `svc` encoding. Integration role is triple-specific assembler rewriting; the main study point is that LFI treats syscalls as indirect calls through a trusted trampoline.

## `sources/llvm-project/llvm/test/MC/AArch64/LFI/tp.s`
LFI special-cases thread-pointer system register accesses: `mrs/msr tpidr_el0` are rewritten to loads/stores through `[x25, #16]`. This documents that thread-pointer state is virtualized in memory instead of exposed as a real system register under `aarch64_lfi`. Integration role is ABI emulation for TLS-related operations; risk is offset or reserved-register convention changes.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch-negative.s`
Negative directive test proving `.arch armv9.6-a+nolsfe` disables LSFE even after it was enabled earlier in the same file. The single instruction `ldfadd h0, h1, [x2]` acts as the feature probe. Integration role is extension toggling in the assembler state machine; risk is leakage of prior feature state across directives.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch.s`
Positive directive smoke test for `.arch armv9.6-a+lsfe`, using `ldfadd` as a minimal proof that the architecture string enables LSFE instructions. It depends only on feature parsing and instruction availability, not byte encodings. Integration role is directive-to-feature wiring.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension-negative.s`
Negative test for `.arch_extension nolsfe`, confirming that explicit extension removal disables a previously enabled LSFE instruction. This is a parser state regression more than an opcode test. Risk is the same as other directive tests: stale feature bits surviving a disable directive.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-arch_extension.s`
Positive smoke test for `.arch_extension lsfe`, again using `ldfadd` as the feature probe. It integrates extension directives with instruction eligibility. Study note: this is the extension-level analogue of the `.arch` and `.cpu` tests.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu-negative.s`
Negative `.cpu generic+nolsfe` regression showing CPU feature strings can explicitly turn LSFE off after `generic+lsfe`. The key behavior is the final instruction rejection, not the textual form of the CPU string itself. Integration role is CPU-string feature resolution.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/directive-cpu.s`
Positive `.cpu generic+lsfe` smoke test that `ldfadd` assembles once LSFE is enabled through the CPU string. This guards one more feature-entry path into the same backend capability. Risk is CPU alias table drift.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd-diagnostics.s`
Large negative suite for LSFE `ldfadd`/`ldbfadd` and their `a/al/l` memory-ordering variants. It enforces matching FP register widths, 64-bit base registers only, and no extra address offsets, so it doubles as a compact specification of the legal operand shape. Integration role is semantic validation for the whole add-family; risk is duplicated diagnostics becoming inconsistent across ordering suffixes.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfadd.s`
Positive encoding matrix for `ldfadd` and `ldbfadd`, spanning half/single/double precision where legal and all `a/al/l` ordering suffixes. The RUN lines also verify feature-gated failure, `<unknown>` disassembly without LSFE, and round-trip re-encoding. Integration role is core MC coverage for the LSFE load-update add family; study note: BF16 variants exist only in half-width source/destination form here.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax-diagnostics.s`
Negative operand validation for `ldfmax`/`ldbfmax` and their ordering variants, mirroring the structure of `ldfadd-diagnostics.s`. The repeated cases intentionally ensure every mnemonic suffix shares the same width and address restrictions. Integration role is broad semantic regression coverage for the max family; risk is drift between normal-FP and BF16 diagnostic paths.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmax.s`
Positive encoding coverage for `ldfmax` and `ldbfmax`, across legal widths, stack/base-register addressing, and `a/al/l` orderings. As with other LSFE positives, it validates exact bytes plus fallback `<unknown>` disassembly when LSFE is removed. Integration role is opcode-table coverage for the floating max load-update family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm-diagnostics.s`
Negative coverage for `ldfmaxnm`/`ldbfmaxnm` and their memory-ordering suffixes. It uses the same invalid-width and invalid-address patterns as the other LSFE diagnostic files, ensuring NaN-handling variants do not accidentally diverge in operand validation. Integration role is semantic consistency for the “maximum-number” family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmaxnm.s`
Positive encoding table for `ldfmaxnm` and `ldbfmaxnm`, again spanning stack/base addresses and `a/al/l` orderings. The exact encodings are the important binary-tooling artifact here, since the textual mnemonic differs from `ldfmax` by only one semantic bit. Risk is opcode collisions or mistaken reuse of the non-`nm` encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin-diagnostics.s`
Negative operand tests for `ldfmin`/`ldbfmin` and all ordering suffixes. Like the rest of the LSFE diagnostics, it checks only legal FP width pairings and simple `[xN]`/`[sp]` addressing. Integration role is parser/validator coverage for the min family; study note: the diagnostic structure is intentionally uniform across LSFE operations.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfmin.s`
Positive MC regression for `ldfmin` and `ldbfmin`, covering all supported widths and `a/al/l` suffixes with exact bytes. The file also exercises `sp` addressing to ensure base-register encoding isn’t limited to general X registers. Integration role is encode/decode coverage for the LSFE min family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfminnm-diagnostics.s`
Negative coverage for `ldfminnm`/`ldbfminnm`, mirroring the patterns in `ldfmin-diagnostics.s` but for the “minimum-number” semantics. It ensures operand validation is shared across plain and `nm` versions rather than reimplemented inconsistently. Risk is especially high here because the mnemonic set is large and repetitive.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/ldfminnm.s`
Positive encoding coverage for `ldfminnm` and `ldbfminnm`, including all ordering suffixes and legal widths. Integration role is regression protection for a large cluster of near-identical opcodes where a single bit distinguishes `min`, `max`, `minnm`, and `maxnm`. Study note: the file is useful for comparing opcode-field progression across the LSFE family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd-diagnostics.s`
Negative validation for store-form LSFE instructions `stfadd`/`stbfadd` and their `l` variants. It checks that only `[xN]`/`[sp]` style addressing is accepted and that BF16 store forms only allow half-precision operands. Integration role is semantic coverage of the store-only half of the LSFE add family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfadd.s`
Positive encoding tests for `stfadd`/`stbfadd` and their `l` variants, spanning half/single/double precision where legal and stack/base addressing. As with the load forms, the file couples byte-accurate encoding checks with feature gating and unknown-disassembly behavior. Integration role is opcode coverage for LSFE store-update add instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax-diagnostics.s`
Negative operand checks for `stfmax`/`stbfmax` and `stfmaxl`/`stbfmaxl`, mostly identical in shape to the add/min diagnostics but for the max store family. This is primarily about rejecting wrong widths and illegal addressing. Integration role is semantic validation parity across LSFE store families.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmax.s`
Positive encoding matrix for `stfmax`/`stbfmax` and `*l` variants, covering legal widths and `[xN]`/`[sp]` bases. The file’s integration role is straightforward MC regression for the store max family. Risk is confusion with the closely adjacent `stfmaxnm` encodings.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm-diagnostics.s`
Negative tests for `stfmaxnm`/`stbfmaxnm` and their `*nml` variants, checking the same width and addressing constraints as the rest of LSFE. This makes sure the “number” variants are not accepted with broader operand shapes. Study note: the store `nm` family only has plain and `l` forms in this subset.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmaxnm.s`
Positive encoding suite for `stfmaxnm`/`stbfmaxnm` and their `l` variants. Important details are exact byte encodings and legal precision coverage, especially that BF16 forms stay half-width only. Integration role is binary-level regression for the store maximum-number family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin-diagnostics.s`
Negative checks for `stfmin`/`stbfmin` and their `l` forms. Like sibling files, it defines the legal address form and rejects width mismatches, especially BF16 misuse. Integration role is semantic validation for the store min family.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfmin.s`
Positive MC coverage for `stfmin`/`stbfmin` and `*l` variants, spanning legal widths and stack/base address encodings. The round-trip and `<unknown>` checks keep encoder and disassembler in sync under LSFE feature gating. Risk is opcode drift relative to `stfadd` and `stfmax`.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm-diagnostics.s`
Negative tests for `stfminnm`/`stbfminnm` and `*nml`, matching the pattern of the other store diagnostics. It ensures the minimum-number forms do not silently accept broader address syntax or wrong widths. Integration role is consistency checking across all LSFE store-number variants.

## `sources/llvm-project/llvm/test/MC/AArch64/LSFE/stfminnm.s`
Positive encoding table for `stfminnm`/`stbfminnm` and their `l` variants. This closes out the LSFE store family with exact bytes, feature gating, and unknown-disassembly checks. Study note: comparing this file to `stfmaxnm.s` is the quickest way to isolate opcode-field differences for the two NaN-aware store families.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-diagnostics.s`
Negative SME test for `addha`, covering invalid ZA tile names, illegal matrix forms like `za0h`/`za0v`, and restricted predicates `p0..p7/m`. The dual feature setup `+sme,+sme-i16i64` reflects that `.s` and `.d` forms have different feature requirements and tile ranges. Integration role is operand-class validation for horizontal accumulate instructions; risk is matrix operand parser regressions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u32.s`
Positive encoding coverage for `addha` on `.s` tiles under `+sme`, exercising many predicate and Z-register combinations. Key symbols are the ZA tile indices `za0..za3`, two restricted predicates, and exact encoding bytes. Integration role is MC regression for the unsigned-32 horizontal accumulate form; study note: this file is mainly about operand-bit placement because the syntax itself is simple.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addha-u64.s`
Positive counterpart for `addha` on `.d` tiles under `+sme-i16i64`, covering the larger valid tile range `za0..za7`. The file verifies that the extension-specific feature gate is enforced independently of plain `+sme`. Integration role is encoder/decoder coverage for the 64-bit accumulate variant.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addspl-diagnostics.s`
Small negative parser test for `addspl`, asserting the immediate range `[-32,31]` and rejecting register operands in the third slot. This is effectively a syntax/constant-range spec for the instruction. Integration role is immediate validation in the SME parser.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addspl.s`
Positive encoding smoke test for `addspl` with zero, negative, maximum positive, and minimum negative immediates, including `sp` as both source and destination. The exact byte encodings document how signed scaled immediates are packed. Integration role is MC coverage for a scalar SME address helper; risk is sign/offset encoding bugs.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl-diagnostics.s`
Negative sibling of `addspl-diagnostics.s`, but for `addsvl`. It enforces the same `[-32,31]` immediate range and forbids a register third operand. Integration role is immediate parsing for the vector-length-scaled helper form.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addsvl.s`
Positive encoding coverage for `addsvl`, again with low/high immediate bounds and `sp` handling. This is structurally parallel to `addspl.s`, making it useful for comparing SPL-vs-SVL opcode fields. Integration role is scalar SME helper instruction coverage.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-diagnostics.s`
Negative tests for `addva`, focused on legal ZA tile ranges and restricted predicate registers. Compared with `addha-diagnostics.s`, this omits the special matrix-shape diagnostics and concentrates on tile index and predicate class. Integration role is parser/validator coverage for vertical accumulate instructions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u32.s`
Positive encoding suite for `addva` on `.s` tiles under plain `+sme`. The cases span many register/predicate combinations, providing good bitfield coverage without changing mnemonic shape. Integration role is MC regression for the 32-bit vertical accumulate form; risk is accidental aliasing with `addha`.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/addva-u64.s`
Positive `.d`-tile version of `addva` under `+sme-i16i64`, verifying the extension-gated 64-bit form and larger ZA tile range. This complements `addva-u32.s` and ensures feature gating is per-variant rather than per-mnemonic only. Study note: compare the opcode byte against `addha-u64.s` to see the horizontal/vertical selector bit.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa-diagnostics.s`
Negative test for BF16 matrix outer-product accumulate `bfmopa`, covering invalid ZA tiles, restricted predicates, wrong predicate qualifiers, and wrong source element widths. The expected legal shape is `za[0-3].s, p?/m, p?/m, z?.h, z?.h`. Integration role is parser and semantic validation for BF16 widening matrix ops.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmopa.s`
Positive encoding regression for `bfmopa`, spanning register extremes and mixed predicate selections with exact byte checks. The file anchors the legal BF16 matrix outer-product syntax and confirms feature gating under plain `+sme`. Main risk is confusion with `bfmops`, since the operand shape is identical and only the opcode differs.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops-diagnostics.s`
Negative counterpart for `bfmops`, with the same tile, predicate, qualifier, and width constraints as `bfmopa-diagnostics.s`. Its role is to ensure the second BF16 matrix-op mnemonic shares the same validation rules. Risk is duplicated validation code getting out of sync between the two mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/bfmops.s`
Positive encoding coverage for `bfmops`, using the same operand matrix as `bfmopa.s` to isolate opcode differences. Integration role is binary regression for the second BF16 matrix outer-product opcode. Study note: this pair is useful when tracing which opcode bit distinguishes accumulate-from-product versus the alternate BF16 matrix semantic.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/directives-negative.s`
Negative assembler-state test ensuring `.arch_extension nosme`, `.arch ... +nosme`, and related disable directives truly revoke access to `sme`, `sme-f64f64`, and `sme-i16i64` instructions. The probe instructions are `zero {za}`, FP64 `fmopa`, and `addha za0.d`. Integration role is feature-state invalidation across multiple SME subextensions.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/directives.s`
Positive mirror of the SME directive tests, showing that `.arch_extension` and `.arch` forms correctly enable base SME, `sme-f64f64`, and `sme-i16i64`. This is state-machine coverage rather than encoding coverage. Study note: it documents the minimal probe mnemonic for each SME subfeature.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fa64-implies-sve2.s`
A very targeted feature-implication test: `+sme-fa64` must imply enough SVE2 support for `ldnt1sh z0.s, p0/z, [z1.s]` to assemble. No encoding bytes are checked; the goal is feature inheritance only. Integration role is backend feature-flag dependency validation.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/feature.s`
Another implication test, verifying that SME-related feature flags imply streaming-compatible SVE instructions (`tbx`) and BF16 support (`bfdot`). The RUN lines cover `+sme`, `+sme-f64f64`, and `+sme-i16i64`, so the implication is shared across the SME family. Integration role is high-level feature composition regression.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-diagnostics.s`
Large negative suite for `fmopa`, covering widening and non-widening forms, tile-range rules (`za0-za3` for `.s`, `za0-za7` for `.d`), restricted predicates, required `/m` qualifiers, and legal source element widths (`.h/.s/.d` depending on form). It is the semantic specification for one of SME’s core matrix FP instructions. Integration role is broad parser/validator coverage; risk is high because many closely related form families share the mnemonic.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-fp64.s`
Positive encoding coverage for double-precision non-widening `fmopa` under `+sme-f64f64`, using many register/predicate combinations. This isolates the FP64 extension-specific opcode family from the broader SME file. Integration role is exact-byte regression for the FP64 matrix outer-product accumulate form.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa.s`
Positive master test for `fmopa` under base SME, split into widening `.s <- .h,.h` and non-widening `.s <- .s,.s` sections. The file verifies exact encodings, feature gating, unknown-disassembly behavior, and round-trip re-encoding across many operand combinations. Integration role is central MC coverage for SME floating matrix outer products; study note: compare it with `fmopa-fp64.s` to separate base-SME and `sme-f64f64` behavior.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-diagnostics.s`
Negative counterpart for `fmops`, structurally identical to `fmopa-diagnostics.s` but for the sibling mnemonic. It validates widening/non-widening operand rules, tile ranges, restricted predicates, `/m` qualifiers, and source widths. Integration role is semantic parity checking between the two floating matrix-op mnemonics.

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-fp64.s`
Positive FP64 non-widening encoding coverage for `fmops` under `+sme-f64f64`, using the same operand spread as `fmopa-fp64.s`. This anchors the exact opcode differences for the FP64 matrix-op sibling. Main risk is opcode confusion with `fmopa`, since the syntax and feature gate are otherwise the same.
