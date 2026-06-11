## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vopc.s`

This chunk is part of an LLVM MC AMDGPU assembler encoding test for GFX9 VOPC compare instructions. It consists of AMDGPU assembly inputs paired with `// CHECK:` expectations that verify the assembler prints the normalized mnemonic form and emits exact byte encodings.

Important instruction families visible here include floating compare variants such as `v_cmp_neq_*`, `v_cmp_nge_*`, `v_cmp_ngt_*`, `v_cmp_nle_*`, `v_cmp_nlg_*`, `v_cmp_nlt_*`, `v_cmp_o_*`, `v_cmp_tru_*`, `v_cmp_u_*`, plus integer true-compare forms like `v_cmp_t_i16/i32/i64` and `v_cmp_t_u16/u32/u64`. The tested type suffixes cover `f16`, `f32`, `f64`, signed integer, and unsigned integer operands.

The test heavily exercises operand encoding rather than algorithmic behavior. It checks scalar and vector sources such as `s1`, `s101`, `v1`, `v255`, register pairs like `v[1:2]`, `v[254:255]`, scalar pairs like `s[100:101]`, special registers such as `exec`, `exec_lo`, `exec_hi`, `vcc`, `vcc_lo`, `vcc_hi`, `flat_scratch`, `flat_scratch_lo`, `flat_scratch_hi`, `m0`, `ttmp15`, and status pseudo-sources like `src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`.

SDWA forms are a major focus. The visible tests validate destination variants including `vcc`, `s[6:7]`, `s[8:9]`, `s[100:101]`, `ttmp[14:15]`, and `flat_scratch`; source modifiers such as `-v1`, `-v2`, `|v1|`, `|v2|`; and selectors including `src0_sel:BYTE_0..BYTE_3`, `WORD_0`, `WORD_1`, `DWORD`, and matching `src1_sel` values. Integer SDWA tests also include `sext(v1)` and `sext(v2)`.

Dependencies are implicit in LLVM’s MC test infrastructure: this file is meant to be assembled by LLVM’s AMDGPU MC assembler and checked by FileCheck against emitted encodings. The chunk itself contains no RUN lines, so the exact invocation is outside this partial view.

Integration-wise, this is regression coverage for AMDGPU instruction parsing, operand canonicalization, and binary encoding. The exact byte arrays are ABI/binary-tooling-relevant because downstream disassemblers, assemblers, object tools, and codegen tests rely on stable instruction encodings.

Risks and maintenance notes: the file is highly repetitive and mechanically generated in style, so copy/paste or generator drift could produce plausible-looking but wrong encodings. The chunk begins and ends mid-file, with the final visible `v_cmp_u_f32_sdwa` `CHECK` line truncated, so conclusions should be limited to the visible instruction cases. When studying it, compare opcode-byte patterns across suffixes: many groups differ mainly in the third/fourth opcode bytes, while SDWA encoding adds the trailing operand/modifier selector bytes.
