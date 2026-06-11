## Chunk: `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vop3.s`

This chunk is a dense AMDGPU MC assembler test for GFX10 VOP3 encodings. It lists assembly instructions followed by FileCheck-style expected disassembly/encoding comments, primarily validating operand parsing, register-class acceptance, modifiers, and byte encodings.

Important coverage includes `v_div_fixup_f32/f64`, `v_add_f64`, `v_mul_f64`, `v_min_f64`, `v_max_f64`, `v_ldexp_f64`, integer multiply variants, division helper ops, SAD/QSAD/MQSAD ops, 64-bit MAD ops, bitwise/shift ops, packed 16-bit ops, interpolation ops, `v_perm_b32`, `v_xad_u32`, `v_lshl_add_u32`, `v_add_lshl_u32`, and 16-bit min/max/convert/fma families. Operands cover VGPRs including boundary registers like `v255` and `v[254:255]`, SGPRs and SGPR pairs, special registers such as `vcc`, `vcc_lo`, `exec`, `exec_lo`, `ttmp`, `m0`, and inline literals like `0`, `-1`, `0.5`, `-4.0`.

The key configuration surface is in check prefixes: `GFX10` for valid encodings, plus `W32`, `W64`, `W32-ERR`, and `W64-ERR` for wavefront-size-sensitive operand forms. `v_div_scale_f32`, `v_mad_u64_u32`, and `v_mad_i64_i32` explicitly validate that scalar destination/carry operands differ between wave32 scalar single-register spelling like `s0`/`s12` and wave64 pair spelling like `s[0:1]`/`s[12:13]`.

This file integrates with LLVM’s MC layer by acting as a regression oracle for the AMDGPU assembler/disassembler encoder. The visible dependencies are implicit: AMDGPU instruction definitions, operand parser rules, diagnostic locations using `:[[@LINE-...]]`, and FileCheck-style matching. Exact `RUN:` lines are not visible in this chunk.

Notable modifier coverage includes source negation, absolute value, `clamp`, output modifiers `mul:2`, `mul:4`, `div:2`, `op_sel:[...]`, interpolation `high`, and attribute operands such as `attr31.x`, `attr0.w`, and `attr0.z`. Several 16-bit and packed instructions validate `op_sel` bit encodings, while a visible `FIXME-GFX10-V_FMA_F16` block documents disabled expectations for `v_fma_f16` `op_sel` forms.

Risks are mostly maintenance risks: the file is highly repetitive and encoding arrays are brittle, so a real instruction-format change can cause broad noisy diffs. Wave32/wave64 diagnostic tests are especially sensitive to operand column positions. The chunk starts and ends mid-file, so top-level test commands and the full coverage boundary are unavailable here.
