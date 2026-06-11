## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_sopp.s`
- Purpose: positive MC encoding/printer regression for GFX11 SOPP-class instructions, driven by `llvm-mc -triple=amdgcn -mcpu=gfx1100 -show-encoding` and `FileCheck`.
- Important coverage: `s_waitcnt`, `s_sendmsg`, `s_delay_alu`, `s_waitcnt_depctr`, `s_wait_event`, and a broad set of fixed/imm SOPP ops such as branches, traps, sleep/prio controls, cache/prefetch ops, and program termination forms.
- Important symbols/config: tests canonical pretty-printing of structured operands like `vmcnt/expcnt/lgkmcnt`, `sendmsg(MSG_...)`, `instid0/instid1/instskip`, `depctr_*` fields, and structured `s_wait_event { dont_wait_export_ready: ... }`.
- Dependencies/integration: exercises the AMDGPU assembler’s operand parser, mnemonic aliasing/canonicalization, and exact byte encodings for GFX11-only control-flow and synchronization instructions.
- Risks: highly brittle to printer spelling changes, field ordering, or bitfield reinterpretation; `s_waitcnt_depctr` especially guards compact field packing and omission of defaulted fields. The visible `s_wait_event ... ; ... a` line also relies on semicolon comment handling remaining permissive.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_t16_err.s`
- Purpose: negative assembler test for true16 mode, expecting operand rejection rather than encoding.
- Important config: `not llvm-mc ... -mcpu=gfx1100 -mattr=+real-true16 ... -filetype=null` with `FileCheck` on stderr.
- Important symbols: `v_mov_b16 v0.l, a0.h`, `s0.h`, and `ttmp0.h` must all fail with `invalid operand for instruction`.
- Dependencies/integration: validates operand-class restrictions for 16-bit lane syntax under real true16 semantics, likely distinguishing valid VGPR half-lanes from AGPR/SGPR/TTMP half operands.
- Risks/study notes: diagnostic column numbers are part of the check, so parser tokenization changes can break this test even if rejection behavior stays correct.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp.s`
- Purpose: positive encoding test for GFX11 `v_interp_*` instructions.
- Important coverage: `v_interp_p10_f32`, `v_interp_p2_f32`, `v_interp_p10_f16_f32`, `v_interp_p2_f16_f32`, and RTZ variants, including explicit `wait_exp:5` and implicit canonical `wait_exp:0`.
- Important symbols: sign modifiers on individual sources (`-v1`, `-v2`, `-v3`), half-register operands (`v1.l`, `v3.l`), and low-half destinations (`v0.l`) for packed 16-bit forms.
- Dependencies/integration: checks 64-bit instruction encodings and canonical pretty-printing for interpolation ops on `gfx1100`.
- Risks/study notes: good file for learning how modifier bits map onto later encoding bytes and how true16 syntax changes operand spelling without changing the overall VINTERP instruction shape.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_alias.s`
- Purpose: alias/canonicalization test for a single VINTERP mnemonic.
- Important symbol: `v_interp_p2_new_f32` must print back as canonical `v_interp_p2_f32 ... wait_exp:0`.
- Dependencies/integration: guards mnemonic alias tables and the asm printer’s choice of canonical spellings.
- Risks/study notes: tiny but important; alias regressions often show up in assembly round-tripping before encoding breaks.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err-fake16.s`
- Purpose: negative VINTERP operand-class test when `-real-true16` is active, run on both `gfx1100` and `gfx1200`.
- Important coverage: SGPR and literal operands are rejected in all three source positions for `v_interp_p10_f16_f32`, `v_interp_p10_f32`, `v_interp_p2_f16_f32`, and `v_interp_p2_f32`.
- Important config: `--implicit-check-not=error:` plus strict whitespace means it is validating exact single diagnostics, not just failure.
- Dependencies/integration: confirms that even in fake16 mode, VINTERP sources remain VGPR-only.
- Risks/study notes: cross-GPU duplication suggests the rule is intended to stay stable across multiple generations; exact column checks make this sensitive to parser formatting changes.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vinterp_err.s`
- Purpose: same negative VINTERP validation as above, but for `+real-true16`.
- Important coverage: rejects SGPR/literal sources for f32 forms and for true16 half-lane forms like `v1.l`/`v3.l`, including low-half destinations `v0.l`.
- Important config: run on both `gfx1100` and `gfx1200`, which makes this a shared semantic contract rather than a single-chip quirk.
- Dependencies/integration: verifies the assembler enforces VGPR-only source classes even when true16 syntax is enabled.
- Risks/study notes: this complements the positive `gfx11_asm_vinterp.s`; together they define both the accepted syntax surface and the hard operand boundaries.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1-fake16.s`
- Purpose: positive encoding test for selected VOP1 half-precision instructions when real true16 is disabled.
- Important config: runs with `-mattr=-real-true16,+wavefrontsize32` and `+wavefrontsize64`, showing these encodings are wavefront-size invariant.
- Important coverage: fake16 forms of `v_ceil_f16`, `v_exp_f16`, `v_floor_f16`, `v_log_f16`, `v_rcp_f16`, `v_rsq_f16`, `v_sqrt_f16`, with source classes spanning VGPRs, SGPRs, special regs (`exec_*`, `vcc_*`, `m0`, `ttmp15`, `null`, `src_scc`), inline literals, and one 32-bit control sample `v_floor_f32`.
- Dependencies/integration: exercises the compatibility path where f16 ops behave like regular 32-bit VGPR destinations rather than `.l/.h` lane-addressed true16 operands.
- Risks/study notes: useful contrast with `gfx11_asm_vop1.s`; the same mnemonic has materially different operand syntax and canonical printing depending on `real-true16`.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1.s`
- Purpose: the main exhaustive positive MC suite for GFX11 VOP1 instructions under `+real-true16`.
- Important symbols/config: the large comment block defines the operand taxonomy being instantiated in the file: `SRC16/32/64`, `OPS16/32/64`, `OPS_32_16`, `OPS_32_64`, `OPS_64_32`. Coverage spans 16/32/64-bit instructions, packed `.l/.h` destinations/sources, scalar/vector/special-register sources, inline literals, and both `e32` and `e64` forms.
- Important behavioral checks: canonical aliases such as `v_cvt_flr_i32_f32 -> v_cvt_floor_i32_f32`, `v_cvt_rpi_i32_f32 -> v_cvt_nearest_i32_f32`, `v_ffbh_i32 -> v_cls_i32`, `v_ffbh_u32 -> v_clz_i32_u32`, `v_ffbl_b32 -> v_ctz_i32_b32`; `v_mov_b16_e64` also checks `op_sel` printing for high/low halves.
- Dependencies/integration: this is a broad regression net over AMDGPU VOP1 parsing, register-class validation, canonical printer output, literal encoding expansion, packed-half encoding, and destination special cases like `v_readfirstlane_b32`.
- Risks/study notes: very brittle by design; any opcode renumbering, alias-policy change, or operand-printer tweak will fail many lines. For study, this file is the clearest visible map of how true16 lane syntax, 64-bit register pairs, special scalar sources, and literal encodings are expected to behave on GFX11.

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop1_dpp16-fake16.s`
- Purpose: positive DPP-variant encoding test for fake16 VOP1 instructions.
- Important config: `-real-true16` plus both wavefront sizes; uses DPP suffixed forms implicitly through modifiers on base mnemonics.
- Important symbols: DPP controls `quad_perm`, `row_half_mirror`, `row_mirror`, `row_ror`, `row_share`, `row_shl`, `row_shr`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`; source modifiers like `-|v127|` are also checked.
- Dependencies/integration: validates parsing and encoding of the DPP operand bundle for fake16 VOP1 ops such as `v_ceil_f16`, `v_exp_f16`, `v_floor_f16`, `v_log_f16`, `v_rcp_f16`, `v_rsq_f16`, and `v_sqrt_f16`.
- Risks/study notes: this file is mainly about the extra DPP control word, not the arithmetic ops themselves. It also shows canonical printing behavior: default masks are often printed explicitly, while `bound_ctrl` only appears when non-default.
