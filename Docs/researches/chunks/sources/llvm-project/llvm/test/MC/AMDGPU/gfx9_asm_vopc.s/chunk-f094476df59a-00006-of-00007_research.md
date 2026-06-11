## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vopc.s`

This chunk is assembly test data for AMDGPU `gfx9` VOPC compare encodings. It is not implementation code; it is a large set of assembler/FileCheck-style expectations pairing each instruction form with exact emitted bytes.

Important visible coverage includes `v_cmpx_*` compare variants across integer and floating-point types: `ne_u32/u64`, `neq_f16/f32/f64`, `nge`, `ngt`, `nle`, `nlg`, `nlt`, `o`, `tru`, `u`, and `t_i16/i32/i64/u16/u32/u64`. The tests cover both compact `_e32` encodings and `_sdwa` encodings. Operand coverage is broad: scalar registers and register pairs such as `s[6:7]`, `s[100:101]`, `ttmp[14:15]`, `vcc`, `flat_scratch`, vector registers including boundary cases like `v255` and `v[254:255]`, special sources such as `exec`, `exec_hi/lo`, `m0`, `src_execz`, `src_scc`, `src_vccz`, and `src_lds_direct`, plus inline immediates and literal constants.

The SDWA cases are the main configuration-heavy portion. They verify `src0_sel` and `src1_sel` selectors for `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`, along with source modifiers such as `-vN`, `|vN|`, and `sext(vN)` where applicable. The repeated expectation that omitted selectors print as `src*_sel:DWORD` is also explicitly tested.

The visible dependency is LLVM’s assembly test convention: `// CHECK:` comments define expected normalized disassembly and byte encodings. The chunk likely integrates with LLVM MC AMDGPU assembler testing by ensuring the parser, operand printer, and binary encoder agree for `gfx9` VOPC/SDWA forms.

Risks are mostly maintenance risks: the file is highly repetitive and encoding-sensitive, so small target-description changes can produce many failures. Because this is a partial chunk, the run lines, target triple, and surrounding test setup are not visible here. Study-wise, this chunk is useful for learning AMDGPU operand encoding patterns: register boundary encodings, scalar-pair destinations, SDWA selector byte positions, and how special source operands map to compact numeric encodings.
