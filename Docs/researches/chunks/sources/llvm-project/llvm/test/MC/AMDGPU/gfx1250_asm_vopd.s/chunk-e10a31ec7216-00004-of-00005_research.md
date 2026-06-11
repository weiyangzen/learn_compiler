## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_vopd.s`

Partial view of an LLVM MC AMDGPU assembler test for `gfx1250` VOPD dual-issue instruction encodings. The chunk is a dense matrix of assembly lines paired with `FileCheck` expectations, verifying that valid `GFX12` assembly prints exact machine-code bytes and that the same instructions are rejected under a wavesize-64 error mode.

Important visible symbols and patterns:
- VOPD separator syntax: `instA ... :: instB ...`.
- Left/right dual opcodes include `v_dual_add_f32`, `v_dual_cndmask_b32`, `v_dual_fmaak_f32`, `v_dual_fmac_f32`, `v_dual_fmamk_f32`, `v_dual_lshlrev_b32`, `v_dual_lshrrev_b32`, `v_dual_max_i32`, `v_dual_min_i32`, `v_dual_max_num_f32`, `v_dual_min_num_f32`, `v_dual_mov_b32`, `v_dual_mul_dx9_zero_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, `v_dual_sub_nc_u32`, and `v_dual_subrev_f32`.
- Operand coverage stresses VGPR extremes (`v6`, `v255`), SGPRs (`s1`, `s105`), temporary/special registers (`ttmp15`, `exec_lo`, `exec_hi`, `vcc_lo`, `vcc_hi`, `m0`), pseudo/special sources (`null`, `src_scc`), inline literals (`0.5`, `-1`), and 32-bit literal constants (`0xaf123456`).
- `GFX12:` checks assert disassembly text plus exact byte encodings.
- `W64-ERR:` checks assert `error: instruction requires wavesize=32`, using `:[[@LINE-2]]:1:` to bind diagnostics to the assembly line two lines above.

Dependencies and integration role:
- This is LLVM lit/FileCheck-style MC test input, relying on test prefixes `GFX12` and `W64-ERR` defined outside this chunk.
- It integrates with AMDGPU assembler/disassembler validation: the same source line must parse, encode, and print correctly for `gfx1250` wave32, while rejecting under wave64.
- Literal operand encoding is ABI/binary-tooling relevant: many expected byte arrays include trailing little-endian literal bytes `[0x56,0x34,0x12,0xaf]`.

Risks:
- Very high duplication makes manual edits error-prone; one opcode byte, operand byte, or `@LINE` offset typo can silently weaken coverage or break unrelated checks.
- Since diagnostics depend on `@LINE-2`, inserting extra comments between an instruction and its `W64-ERR` line would invalidate expected locations.
- The matrix appears generated or mechanically expanded; hand-maintaining isolated cases risks inconsistent coverage across opcode/operand combinations.
- Exact encodings make this test sensitive to intentional instruction encoding changes; updates must distinguish real ISA changes from test drift.

Study notes:
- Treat each assembly/comment triplet as a contract: source syntax, expected encoded bytes, and expected wave64 rejection.
- Compare opcode families by the middle encoding bytes, while source operand codes are visible in repeated first/second operand byte positions.
- The chunk is mainly about operand-class acceptance and encoding boundaries, not runtime semantics.
