## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vopc.s`

This chunk is an LLVM MC assembler/disassembler-style regression test for AMDGPU GFX8 VOPC compare instructions, focused on `v_cmpx_tru_*` and `v_cmpx_u_*` forms for `f16`, `f32`, and `f64`. Each instruction is paired with a `// CHECK:` line asserting the normalized printed mnemonic and exact machine-code encoding bytes.

Important visible instruction families:

- `v_cmpx_tru_f16`, `v_cmpx_tru_f32`, `v_cmpx_tru_f64`
- `v_cmpx_u_f16`, `v_cmpx_u_f32`, `v_cmpx_u_f64`
- SDWA variants such as `v_cmpx_tru_f32_sdwa` and `v_cmpx_u_f16_sdwa`

The test exercises operand encoding for scalar registers, vector registers, special registers, inline constants, literal constants, register-pair operands for `f64`, and modifiers. Visible special operands include `vcc`, `exec`, `exec_lo/hi`, `flat_scratch`, `m0`, `src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`, `tba`, `tma`, `ttmp`, and `vcc_lo/hi`.

The SDWA coverage is especially dense. It checks `src0_sel` and `src1_sel` selectors for `BYTE_0` through `BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`, plus defaulting behavior where only one selector is specified and the other is printed as `DWORD`. It also verifies source modifiers such as negation, absolute value, and `clamp`, with expected modifier bits reflected in the trailing SDWA encoding bytes.

Dependencies are test-harness level rather than source-code imports: the file depends on LLVM’s MC AMDGPU assembler, instruction printer, and FileCheck-style `CHECK` comments. The visible content assumes the surrounding test invocation runs this assembly for a GFX8 target and compares emitted encodings.

Integration role: this chunk protects the AMDGPU VOPC encoding table and parser/printer behavior. It is ABI/binary-tooling relevant because it asserts exact byte encodings for instruction forms, including literal-extension bytes and SDWA modifier fields.

Risks and study notes:

- Exact byte checks are brittle by design; any encoding-table change must be intentional.
- `f64` operands use register pairs such as `v[2:3]` and `s[100:101]`; pair alignment and range handling are important.
- Literal constants are little-endian in the emitted byte list.
- SDWA aliases print without the `_sdwa` suffix in `CHECK` output, so parser aliases and printer normalization are both under test.
- Boundary registers like `v255`, `v[254:255]`, and `s101` are included to catch operand-width and high-register encoding errors.
