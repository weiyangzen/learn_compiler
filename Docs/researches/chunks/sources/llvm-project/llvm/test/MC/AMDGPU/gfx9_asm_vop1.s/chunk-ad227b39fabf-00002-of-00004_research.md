## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop1.s`

This chunk is a partial LLVM MC assembler regression test for AMDGPU GFX9 VOP1 instructions. It is assembly test data, not implementation code. Each instruction line is paired with a `// CHECK:` expectation that verifies normalized disassembly text and exact emitted encoding bytes.

Purpose: validate parsing and encoding of many unary vector operations across base E32, DPP, and SDWA forms. Visible opcode families include `v_cvt_*` conversions, `v_exp_*`, `v_ffbh_*`, and `v_ffbl_b32`, with variants for `f16`, `f32`, `f64`, signed/unsigned integer conversions, normalized 16-bit conversion, legacy exponential, first-bit find high/low, and byte extraction/conversion forms.

Important symbols/configuration:
- E32 forms: examples include `v_cvt_f64_f32_e32`, `v_cvt_i32_f32_e32`, `v_exp_f32_e32`, `v_ffbh_i32_e32`.
- DPP forms: use controls such as `quad_perm`, `row_mask`, `bank_mask`, `bound_ctrl`, `row_bcast`, `row_half_mirror`, `row_mirror`, `row_shl`, `row_shr`, `row_ror`, `wave_shl`, `wave_shr`, `wave_rol`, `wave_ror`.
- SDWA forms: use `dst_sel`, `src0_sel`, `dst_unused`, plus modifiers like `clamp`, `mul:2`, `mul:4`, `div:2`, `sext(v1)`, `-v1`, and `|v1|`.
- Operand coverage includes VGPRs (`v1`, `v5`, `v255`, register pairs), SGPRs (`s1`, `s101`, `s[100:101]`), special registers (`exec`, `exec_hi`, `exec_lo`, `vcc`, `vcc_hi`, `vcc_lo`, `flat_scratch`, `m0`, `ttmp15`), source condition symbols (`src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`), and inline literals.

Dependencies visible from the file are LLVM’s MC assembler/disassembler behavior, AMDGPU GFX9 instruction definitions, and FileCheck-style `CHECK` comments. The exact test runner invocation is outside this chunk, so target triple, feature flags, and `RUN:` lines are not visible here.

Integration role: this file protects the AMDGPU assembler encoding surface. It checks that accepted source syntax maps to stable canonical printed forms and exact machine-code bytes, including default operand normalization such as omitted `src0_sel` becoming `src0_sel:DWORD` and omitted `dst_unused` becoming `UNUSED_PRESERVE` in several SDWA cases.

Risks:
- The test is highly repetitive and byte-exact, so small tablegen or printer changes can cause large churn.
- Defaults are semantically important; for example some omitted SDWA fields are expected to print explicitly, and one visible `bound_ctrl:0` input checks as `bound_ctrl:1`.
- The chunk starts and ends mid-file, so surrounding architecture setup and adjacent opcode coverage cannot be evaluated from this view.

Study notes: read each opcode block as a matrix: base E32 operand encodings first, then DPP control encodings, then SDWA selection/modifier encodings. The main value is not algorithmic logic but exhaustive ABI/binary-tooling coverage for AMDGPU instruction syntax, operand classes, modifiers, and encoding bytes.
