## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx8_asm_vopc.s`

This chunk is a generated-style LLVM MC assembler test for AMDGPU GFX8 VOPC compare instructions. It verifies that textual assembly for many `v_cmp_*` forms is accepted and encoded into exact byte sequences, with `// CHECK:` lines serving as FileCheck expectations.

Important instruction families visible here include floating compares such as `v_cmp_lg_f16/f32/f64`, `v_cmp_lt_f16/f32/f64`, `v_cmp_neq_*`, `v_cmp_nge/ngt/nle/nlg/nlt_*`, `v_cmp_o_*`, `v_cmp_tru_*`, `v_cmp_u_*`, and integer/unsigned forms such as `v_cmp_lt_i16/i32/i64`, `v_cmp_lt_u16/u32/u64`, `v_cmp_ne_*`, and `v_cmp_t_*`. The destination is consistently `vcc`, while operands cover scalar registers, vector registers, register pairs for 64-bit types, inline constants, literal constants, and special source registers.

The chunk heavily exercises operand encoding coverage:
- Inline constants: `-1`, `-4.0`, `0`, `0.5`.
- Literal immediates: `0x3456`, `0xfe0b`, `0x3f717273`, `0xaf123456`, encoded with trailing little-endian literal bytes.
- Scalar/special sources: `s1`, `s101`, `exec_lo`, `exec_hi`, `exec`, `flat_scratch`, `m0`, `vcc_lo`, `vcc_hi`, `vcc`, `src_execz`, `src_vccz`, `src_scc`, `src_lds_direct`, `tba`, `tma`, and `ttmp`.
- Vector edge cases: `v1`, `v2`, `v255`, `v[1:2]`, `v[254:255]`, `v[2:3]`.

A major visible test axis is SDWA syntax. The `_sdwa` cases validate source selectors such as `src0_sel:BYTE_0..BYTE_3`, `WORD_0`, `WORD_1`, and `DWORD`, plus defaulting behavior where one selector is omitted but the check expects `DWORD`. Floating SDWA cases also test modifiers `-vN`, `|vN|`, and `clamp`; integer SDWA cases test `sext(vN)`. These checks are ABI/binary-tooling-relevant because each modifier changes specific encoding bytes.

Dependencies are implicit LLVM test infrastructure: this assembly is meant to be run through LLVM’s AMDGPU MC assembler/disassembler path and checked by FileCheck. The visible source has no functions or runtime symbols; the “symbols” are instruction mnemonics, register names, modifiers, and expected machine encodings.

Integration role: this file guards AMDGPU GFX8 assembler encoding stability for VOPC compare instructions. Regressions in operand parsing, SDWA modifier handling, register-number encoding, literal handling, or instruction opcode tables should surface as mismatches against the `CHECK` encodings.

Risks and study notes: the file is highly repetitive and likely generated, so manual edits are error-prone. A single opcode-byte or modifier-byte typo can hide or create backend regressions. When studying it, compare instruction families by opcode byte patterns and focus on deltas: type suffix (`f16/f32/f64/i/u`), comparison predicate (`lt`, `ne`, `neq`, `nle`, etc.), operand width, SDWA selector byte, and modifier bits.
