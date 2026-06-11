## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd.s`

This chunk is a generated-style AMDGPU MC assembler test for `gfx1250` VOPD dual-issue encodings. It verifies that pairs of `v_dual_*` vector instructions assembled with `::` are accepted for GFX12/wave32 and produce exact byte encodings, while the same source is rejected under a wave64 configuration with `instruction requires wavesize=32`.

Important visible instruction families include `v_dual_mov_b32`, `v_dual_lshlrev_b32`, `v_dual_max_num_f32`, `v_dual_min_num_f32`, `v_dual_mul_dx9_zero_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, `v_dual_subrev_f32`, `v_dual_add_f32`, `v_dual_add_nc_u32`, `v_dual_cndmask_b32`, `v_dual_fmaak_f32`, `v_dual_fmac_f32`, and `v_dual_fmamk_f32`. The test heavily varies operand classes: VGPRs including edge register `v255`, SGPRs like `s1`/`s105`, special registers `ttmp15`, `vcc_lo`, `vcc_hi`, `exec_lo`, `exec_hi`, `m0`, `null`, `src_scc`, and inline/immediate literals such as `-1`, `0.5`, and `0xaf123456`.

The comments are the executable test oracle. `// GFX12:` lines check canonical printed assembly plus exact encoding bytes. `// W64-ERR:` lines use `:[[@LINE-2]]:1:` to tie diagnostics to the instruction two lines above, so line spacing is part of the test contract. Literal operands add trailing dword bytes, for example `0xaf123456` appears as little-endian `[0x56,0x34,0x12,0xaf]`.

Dependencies are the LLVM MC AMDGPU assembler, the test runner/FileCheck machinery, and check prefixes visible as `GFX12` and `W64-ERR`. The unseen RUN lines likely define the exact `llvm-mc` invocations and target feature flags; this chunk alone only shows the expected check behavior.

Integration role: this is regression coverage for AMDGPU VOPD encoding tables, operand parsing, canonical printing, literal handling, special-register source encoding, and wave-size feature validation for `gfx1250`. It is ABI/binary-tooling relevant because it pins exact machine-code bytes for instruction encodings.

Risks and study notes: the file is intentionally repetitive and brittle; any encoding-table change, operand-class rule change, diagnostic wording change, or line movement can break many checks. The first visible instruction begins with `mov_b32` but checks canonical `v_dual_mov_b32`, suggesting alias/canonicalization coverage or a chunk boundary artifact. The chunk ends mid-test, so do not infer completeness of the final `v_dual_subrev_f32` block from this partial view.
