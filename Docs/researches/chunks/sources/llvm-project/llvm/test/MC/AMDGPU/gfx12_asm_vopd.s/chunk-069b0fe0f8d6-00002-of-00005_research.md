## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd.s`

This chunk is part of an LLVM MC assembler test for AMDGPU GFX12 VOPD dual-issue instructions. It consists of assembly inputs paired with `FileCheck` expectations for successful GFX12 encodings and `W64-ERR` expectations asserting that the same instructions are rejected for wave64 mode with `instruction requires wavesize=32`.

Important visible instruction forms include `v_dual_fmaak_f32`, `v_dual_fmac_f32`, `v_dual_fmamk_f32`, and `v_dual_max_num_f32` paired via `::` with second-slot VOPD operations such as `v_dual_add_f32`, `v_dual_add_nc_u32`, `v_dual_and_b32`, `v_dual_cndmask_b32`, `v_dual_dot2acc_f32_f16`, `v_dual_lshlrev_b32`, `v_dual_min_num_f32`, `v_dual_mul_dx9_zero_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, `v_dual_subrev_f32`, and `v_dual_mov_b32`. The test stresses operand encoding across VGPRs (`v1`, `v2`, `v255`), SGPR-like operands (`s1`, `s105`), special registers (`exec_lo`, `exec_hi`, `vcc_lo`, `vcc_hi`, `m0`, `ttmp15`, `src_scc`, `null`), inline constants (`-1`, `0.5`), and 32-bit literals such as `0xaf123456`.

The main configuration visible is the use of check prefixes `GFX12` and `W64-ERR`. `GFX12` lines validate exact byte encodings, including 8-byte encodings for non-literal forms and 12-byte encodings when a literal operand is emitted. `W64-ERR` lines use `:[[@LINE-2]]:1:` to bind the expected diagnostic to the preceding instruction, making line proximity important.

Dependencies are implicit LLVM MC test infrastructure: the assembler must parse AMDGPU syntax, emit GFX12 machine encodings, and produce diagnostics consumed by FileCheck. The file also depends on the AMDGPU operand encoding model for packed VOPD instructions, especially special-source encodings such as `null` as `0x7c`, `exec_lo`/`exec_hi`, `vcc_lo`/`vcc_hi`, and inline constants.

Integration role: this chunk is a generated-looking coverage matrix for GFX12 VOPD operand combinations. It protects assembler/disassembler encoding behavior for first-slot and second-slot instruction pairings, literal placement, max register numbers, special register operands, and wave32-only enforcement.

Risks: because expectations are exact byte arrays, any TableGen or encoder change can cause broad failures even for small semantic changes. The repeated `W64-ERR` line-relative checks are fragile if instructions or comments are inserted without preserving spacing. Literal-heavy cases also risk masking which slot owns the literal unless each encoding is reviewed carefully.

Study notes: read this as an encoding truth table, not hand-written algorithmic code. Useful patterns are opcode-byte differences between instruction families, low-byte source encodings for special operands, and the transition from compact 8-byte encodings to 12-byte encodings when `0xaf123456` or similar literals are present.
