## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd3.s` (partial chunk)

This chunk is an LLVM MC assembler test for AMDGPU `gfx1250` VOPD3 dual-issue instructions. It is not implementation code; it is an encoding/diagnostic oracle that checks exact assembled bytes for valid instruction pairs and verifies that the same forms are rejected for wave64 with `instruction requires wavesize=32`.

Important visible structures:
- Dual-issue syntax uses `lhs :: rhs`, e.g. `v_dual_lshrrev_b32 ... :: v_dual_max_num_f32 ...`.
- Positive expectations use `// GFX1250:` with full 12-byte encodings, so this file is validating opcode selection, operand-class encoding, register-number packing, literal encoding, and special-register encodings.
- Negative expectations use `// W64-ERR:` immediately after each valid case, showing these VOPD3 forms are wave32-only.
- Operand coverage is broad and systematic: vector regs (`v1`, `v255`, `v[254:255]`), scalar regs (`s1`, `s105`, `s[104:105]`), special regs (`ttmp15`, `ttmp[14:15]`, `exec`, `exec_lo`, `exec_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `m0`, `src_scc`), and literals (`-1`, `0.5`).
- Opcode families covered in this slice include integer shifts and arithmetic (`v_dual_lshrrev_b32`, `v_dual_ashrrev_i32`, `v_dual_lshlrev_b32`, `v_dual_add_nc_u32`, `v_dual_sub_nc_u32`), FP32 ops (`v_dual_add_f32`, `v_dual_sub_f32`, `v_dual_subrev_f32`, `v_dual_mul_f32`, `v_dual_mul_dx9_zero_f32`, `v_dual_fma_f32`, `v_dual_fmac_f32`, `v_dual_max_num_f32`, `v_dual_min_num_f32`, `v_dual_cndmask_b32`), bit op forms (`v_dual_bitop2_b32 ... bitop3:0x88/0x91/0x92/0x93`), and FP64 forms (`v_dual_fma_f64`, `v_dual_add_f64`, `v_dual_mul_f64`, `v_dual_max_num_f64`).

Dependencies and integration role:
- The file depends on LLVM’s AMDGPU MC parser/encoder and whatever test harness runs these `GFX1250` and `W64-ERR` check prefixes.
- Its role is binary-tooling critical: it locks down exact encoding behavior for new `gfx1250` VOPD3 instruction combinations and operand forms, preventing silent regressions in assembler output or wave-size validation.

Risks and maintenance concerns:
- The chunk is highly repetitive and appears generated or mechanically expanded; this improves coverage but makes manual review and targeted updates error-prone.
- Because encodings are asserted byte-for-byte, any backend bitfield change will cause large, noisy diffs.
- Special-register and packed-register cases (`v[254:255]`, `s[104:105]`, `exec`, `vcc`, `ttmp`) are especially valuable because they hit boundary and alias-like encodings that commonly regress.
- The chunk ends mid-token (`v_dual_max_nu`), so this is only a partial view; conclusions should be limited to the visible opcode families and patterns.

Study notes:
- Read this as a coverage matrix: each block holds one opcode pairing constant while varying operand classes to prove encoding table correctness.
- The low byte changes in the emitted encoding are useful for spotting opcode-family switches; operand substitutions then perturb the operand fields in predictable positions.
- FP64 cases demonstrate the extra constraint surface around even/paired VGPR operands and 64-bit scalar/special register pairs, which is often where MC encoding bugs surface first.
