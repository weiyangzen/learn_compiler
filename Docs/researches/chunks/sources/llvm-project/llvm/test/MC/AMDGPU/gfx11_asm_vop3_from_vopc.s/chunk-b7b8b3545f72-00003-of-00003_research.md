## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_from_vopc.s`

This chunk is an LLVM MC assembler test for AMDGPU GFX11 VOP3/E64 compare instructions derived from VOPC forms. It verifies both successful encodings and operand-validation failures across wave32 and wave64 modes.

Important visible instruction families include `v_cmp_t_*_e64`, `v_cmp_tru_*_e64`, and `v_cmp_u_*_e64` for `f16`, `f32`, `f64`, `i32`, `i64`, `u32`, and `u64`. The test checks scalar and vector operand forms, register-pair operands for 64-bit data, special registers such as `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`, `src_scc`, `ttmp*`, and `null`, plus inline literals like `0xaf123456` and `0xfe0b`.

The main configuration encoded in the checks is wave-size legality. `W32` accepts single SGPR destinations such as `s5`, `s105`, `vcc_lo`, and `ttmp15`, while `W64` rejects those with `invalid operand for instruction`. Conversely, `W64` accepts 64-bit destination pairs such as `s[10:11]`, `s[104:105]`, `vcc`, and `ttmp[14:15]`, while `W32-ERR` rejects them. `GFX11` checks cover cases that appear legal independent of those `W32`/`W64` split checks, especially `null` destinations with source modifiers and `clamp`.

The test depends on LLVM’s `llvm-mc`/FileCheck-style comment conventions. Check prefixes visible here are `W32`, `W64`, `W32-ERR`, `W64-ERR`, and `GFX11`. Encoding comments assert exact emitted bytes, so this file is tied directly to AMDGPU instruction encoding tables, operand parser behavior, and diagnostic locations.

Integration-wise, this file protects the AMDGPU assembler/disassembler contract for GFX11 VOP3 compare encodings. It exercises operand class selection, wave-size-sensitive destination width, special-register aliases, literal emission, source modifiers (`-`, `| |`, `-| |`), `clamp`, and `op_sel` for packed `f16` lane selectors such as `.l` and `.h`.

Risks in this area are mostly test brittleness and coverage gaps. Exact byte encodings are valuable but will fail on any intentional encoding-table change. Diagnostic checks use `:[[@LINE-n]]:column`, so inserting or rearranging instructions can silently require line-offset and column updates. The chunk is highly repetitive; generated or table-driven maintenance would reduce the chance of inconsistent expected encodings, but the visible file itself provides no generator context.

Study notes: read each block as a matrix over data type, destination width, source operand class, and wave mode. The recurring pattern is that W32 expects 32-bit condition destinations, W64 expects 64-bit condition destinations, and the same opcode byte changes by compare predicate/type, for example `0x1f` for `v_cmp_t_f32_e64`, `0x2f` for `v_cmp_t_f64_e64`, `0x47` for `v_cmp_t_i32_e64`, and `0x4f` for `v_cmp_t_u32_e64`.
