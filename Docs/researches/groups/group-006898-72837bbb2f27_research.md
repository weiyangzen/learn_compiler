## `sources/llvm-project/llvm/test/MC/AMDGPU/mai-gfx950.s`
- Purpose: exhaustive MC-layer encoding/acceptance test for GFX950 MAI instructions, especially MFMA, scaled MFMA, `v_mfma_ld_scale_b32`, integer MFMA, and SMFMAC variants.
- Important configuration: `llvm-mc -triple=amdgcn -mcpu=gfx950 -show-encoding` must accept and print exact encodings; `gfx942`, `gfx90a`, and `gfx1010` must reject the same mnemonics with `instruction not supported on this GPU`.
- Important symbols/operands: `cbsz`, `blgp`, `abid`, `op_sel`, `op_sel_hi`, `a[...]` accumulator tuples, `v[...]` VGPR tuples, inline constant `1.0`, and mixed-width FP8/BF8/FP6/BF6/FP4 cases. The comments define the semantic mapping of `cbsz`/`blgp` values to source element formats.
- Dependencies/integration: depends on AMDGPU assembler parsing, register-class validation, operand-width rules, and exact encoder bit placement for MAI/SMFMAC opcodes. It is effectively a conformance test for new GFX950 instruction forms.
- Risks/study notes: coverage is broad but very pattern-heavy, so maintenance is brittle; a small encoding rule change will fan out widely. Visible gaps are acknowledged by `FIXME: Test neg, clamp`. There are also duplicate cases and one visibly truncated encoding comment near the corrected-width `v_mfma_scale_f32_16x16x128_f8f6f4` `cbsz:2 blgp:3` case, which makes that assertion easy to mistrust during debugging.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mai.s`
- Purpose: baseline MAI-era assembler test for GFX908, covering accumulator register moves (`v_accvgpr_read/write`) and many early MFMA forms.
- Important configuration: both RUN lines use `gfx908`; one checks encodings, the other checks diagnostics. `NOGFX908` assertions verify operand-class restrictions rather than GPU support failures.
- Important symbols/operands: `aN` accumulator registers, aliases `v_accvgpr_read`/`write`, inline constants like `-2.0`, and MFMA modifiers `cbsz`, `abid`, `blgp`. The file systematically varies VGPR vs ACCVGPR operands to show legal cross-class combinations.
- Dependencies/integration: exercises AMDGPU MC parser aliases, inline-constant handling, accumulator register encoding, and MFMA tuple encoding for several data types (`f32`, `f16`, `i8`, `bf16`).
- Risks/study notes: the test is mostly a combinatorial legality matrix, so it is useful for understanding operand encoding patterns but less useful for semantics. Error coverage for `v_accvgpr_write` clearly documents that only VGPRs or inline constants are valid sources.

## `sources/llvm-project/llvm/test/MC/AMDGPU/max-branch-distance.s`
- Purpose: negative assembler test proving `s_branch` immediate range enforcement.
- Important configuration: assembling to object must fail, and `FileCheck` expects `branch size exceeds simm16`.
- Important symbols/structure: `.fill 32768, 4, 0x0000007e` pads the block with `v_nop` words so the backward branch to `LBB0_0` exceeds the signed 16-bit branch displacement.
- Dependencies/integration: depends on layout/fixup computation in the AMDGPU MC assembler, not instruction encoding detail.
- Risks/study notes: this is a boundary-condition regression test; if instruction sizes or branch-range calculation change, this file will catch off-by-one errors in displacement accounting.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd.s`
- Purpose: positive test for AMDGPU-specific assembler expression functions `max(...)` and `or(...)`, plus absolute symbol emission for `.set`.
- Important configuration: one RUN checks textual assembly printing, one emits an object, and `llvm-objdump --syms` verifies resolved absolute symbol values.
- Important symbols: scalar constants (`zero`, `one`, `i64_max`, `i64_min`), derived `.set` symbols using nested `max`/`or`, subexpressions, negative numbers, and extreme 64-bit values.
- Dependencies/integration: depends on expression parsing, constant folding, symbol table emission, pretty-printing of expressions, and correct 64-bit signed/unsigned handling in the assembler.
- Risks/study notes: this file documents evaluator behavior at the edges: single-argument `max/or`, recursive subexpressions, boolean-ish `or`, and interaction with symbols named `max`/`or`. It is a good reference for what the AMDGPU assembler extends beyond generic MC expression syntax.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mcexpr_amd_err.s`
- Purpose: negative companion to `mcexpr_amd.s`, validating parser diagnostics for malformed `max(...)` and `or(...)` expressions.
- Important configuration: `llvm-mc ... -filetype=null` must fail, and `FileCheck` matches both parser-local errors and the generic trailing `missing expression` diagnostics.
- Important symbols/cases: empty argument lists, trailing commas, leading commas, doubled commas, missing commas, missing closing parens, and missing required `(` after `max`.
- Dependencies/integration: depends on error recovery quality in the AMDGPU expression parser, not just rejection.
- Risks/study notes: diagnostic wording is part of the contract here, so parser refactors can break tests even when syntax rejection remains correct. One check prefix is lowercase `asm` in a comment, which is visually inconsistent but likely harmless because the real check line uses `ASM`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg-err-gfx942.s`
- Purpose: GPU-feature gating test showing a set of MIMG instructions are unsupported on `gfx942`.
- Important configuration: every line is assembled with `-mcpu=gfx942` and must fail with `instruction not supported on this GPU (gfx942): <mnemonic>`.
- Important symbols/coverage: image atomics, gather, resinfo, load/store, mip/pck/sgn/sample variants; modifiers include `dmask`, `unorm`, `glc`, `lwe`, `a16`.
- Dependencies/integration: this is a pure feature-availability test for the AMDGPU target feature tables and mnemonic gating.
- Risks/study notes: the value is in ensuring target tables do not accidentally inherit support from nearby GPUs. Because the file is autogenerated, it likely mirrors a machine-readable instruction set list rather than handpicked edge cases.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg-err.s`
- Purpose: negative validation for MIMG operand rules across several GPU families, especially data-size vs `dmask`/`tfe`/`d16` consistency and gather/atomic `dmask` legality.
- Important configuration: same source is assembled against `tahiti`, `fiji`, `gfx900`, and `gfx90a`, with different expected diagnostics per target prefix.
- Important symbols/cases: invalid atomic `dmask`, mismatched destination tuple widths, `tfe` interactions, `image_gather4_cl` requiring exactly one `dmask` bit, and the different gfx90a wording (`invalid operand for instruction`) vs older GPUs’ richer size/dmask messages.
- Dependencies/integration: depends on target-specific operand validation logic in the AMDGPU assembler, not just mnemonic support.
- Risks/study notes: this file shows that diagnostics are intentionally target-dependent. It is useful when changing validator ordering, because gfx90a often fails earlier with generic operand errors while older targets reach specialized size checks.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg-gfx90a.s`
- Purpose: positive encoding test for MIMG instructions newly supported on `gfx90a`.
- Important configuration: `llvm-mc -mcpu=gfx90a -show-encoding` must accept each instruction and print exact 8-byte encodings.
- Important symbols/coverage: image atomics, `image_get_resinfo`, `image_load/store`, mip/pck/sgn variants, and `image_sample`; modifiers include `dmask`, `unorm`, `glc`, `lwe`, `a16`.
- Dependencies/integration: complements the negative `mimg-err*.s` files by proving feature enablement and encoder bit layouts for gfx90a MIMG forms.
- Risks/study notes: the file is concise but strategically chosen: it covers one representative encoding per mnemonic family, which is enough to catch opcode-map regressions without reproducing the full combinatorial matrix from `mimg.s`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mimg.s`
- Purpose: main cross-generation MIMG conformance file, mixing positive encodings and negative diagnostics from SI through GFX9.
- Important configuration: multiple RUN lines split by GPU family and by encode-vs-error mode; prefixes like `SICI`, `VI`, `GFX89`, `GFX9`, `NOSICI`, `NOVI`, `NOGFX9` capture architectural differences.
- Important symbols/coverage: image load/store/sample/atomic/gather instructions; modifiers `dmask`, `tfe`, `glc`, `slc`, `r128`, `lwe`, `da`, `d16`, `a16`; packed vs unpacked `d16`; PCK variants; and register tuple width normalization (`v237`, `v[237:240]`, etc.).
- Dependencies/integration: this is the central AMDGPU MIMG assembler regression suite. It validates parser normalization, feature gating, encoding fields, and target-specific operand rules in one place.
- Risks/study notes: several `FIXME` comments explicitly note tests that are semantically imperfect because `r128` assumes a 128-bit `SRSRC`. That makes the file especially important when refactoring validation order: some “correct” behavior here is knowingly shaped by legacy syntax quirks.

## `sources/llvm-project/llvm/test/MC/AMDGPU/misaligned-vgpr-tuples-err.s`
- Purpose: negative test for tuple alignment and register-class legality on `gfx90a`.
- Important configuration: assembly must fail; `FileCheck` matches specific operand-position errors and one explicit register-class diagnostic: `vgpr tuples must be 64 bit aligned`.
- Important symbols/cases: misaligned `v[1:2]`, `v[1:3]`, `v[1:4]`, invalid ACCVGPR destinations for memory/image ops, illegal image tuple widths, bad `image_atomic_*` coordinate tuples, and MFMA tuple misalignment.
- Dependencies/integration: depends on operand parser normalization plus backend register-class validators for memory, image, arithmetic, and MFMA instructions.
- Risks/study notes: this file is a focused guard against silent tuple-rounding or lax alignment acceptance. It also shows that some failures are caught as generic invalid operands while others surface as a more specific register-class error, which matters when changing validator layering.

## `sources/llvm-project/llvm/test/MC/AMDGPU/mtbuf-gfx10.s`
- Purpose: broad GFX10 MTBUF syntax/encoding test covering legacy numeric `format:` syntax, symbolic split `dfmt/nfmt` syntax, unified `BUF_FMT_*` syntax, and corresponding error handling.
- Important configuration: `gfx1010` encoding checks use `GFX10`; failure checks use `GFX10-ERR`. The file mixes positive legacy-format tests, negative legacy syntax tests, positive symbolic-format tests, negative symbolic-format tests, and positive/negative unified-format tests.
- Important symbols/coverage: `tbuffer_load/store_format_{x,xy,xyz,xyzw}`, `d16` forms, `idxen`, `offen`, `glc`, `slc`, `dlc`, `a16`, scalar vs immediate offsets, `BUF_DATA_FORMAT_*`, `BUF_NUM_FORMAT_*`, and unified `BUF_FMT_*`.
- Dependencies/integration: exercises MTBUF parser evolution on GFX10, especially format-name resolution, expression parsing inside `format:`, mapping symbolic format pairs to unified hardware encodings, and encoder bit placement.
- Risks/study notes: this file is both parser and encoder documentation. It is especially valuable because it records accepted backward-compatible syntax forms and expected rejection modes for malformed format lists. The many accepted synonyms also make it brittle: small parser changes can break user-facing compatibility even if encoding logic is untouched.
