## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopd.s`

This chunk is the tail of an LLVM MC assembly test for AMDGPU GFX12 VOPD instructions. The visible cases exercise `v_dual_subrev_f32` paired with many second-slot `v_dual_*` operations, checking both successful GFX12 encodings and rejection under wave64.

Important visible patterns:

- Primary instruction under test: `v_dual_subrev_f32`.
- Pair separator: `::`, indicating a dual-issued VOPD pair.
- Second-slot operations covered include:
  - floating arithmetic: `v_dual_add_f32`, `v_dual_mul_f32`, `v_dual_sub_f32`, `v_dual_subrev_f32`
  - min/max: `v_dual_min_num_f32`, `v_dual_max_num_f32`
  - multiply variants: `v_dual_mul_dx9_zero_f32`
  - fused/mad-style forms: `v_dual_fmac_f32`, `v_dual_fmaak_f32`, `v_dual_fmamk_f32`
  - integer/bit ops: `v_dual_add_nc_u32`, `v_dual_and_b32`, `v_dual_lshlrev_b32`
  - move/select/dot: `v_dual_mov_b32`, `v_dual_cndmask_b32`, `v_dual_dot2acc_f32_f16`
- Operand coverage includes high VGPRs such as `v255`, special operands `vcc_lo`, `exec_hi`, `null`, and inline/immediate constants such as `0xaf123456` and `0xfe0b`.

The test depends on LLVM’s MC assembler/disassembler test harness and FileCheck-style prefixes. Each instruction has a `// GFX12:` check with exact encoded bytes, and a corresponding `// W64-ERR:` diagnostic expecting `instruction requires wavesize=32`. The `:[[@LINE-2]]:1:` pattern ties each expected error to the assembly line two lines above.

Integration-wise, this file validates AMDGPU GFX12 VOPD instruction encoding and feature gating. The exact byte arrays are ABI/binary-tooling-relevant because they lock down assembler output for these instruction forms, including immediate extension words where present.

Risks and maintenance notes:

- The checks are brittle by design: any legitimate encoding-table change must update exact byte sequences.
- The `@LINE-2` diagnostics depend on the strict three-line pattern: instruction, `GFX12` check, `W64-ERR` check.
- Immediate-bearing forms emit 12-byte encodings in the visible chunk, while register-only/special-register forms commonly emit 8 bytes; this distinction is important when reviewing encoding regressions.
- The repeated wave64 rejection confirms these dual forms are wave32-only in the tested mode; changes to subtarget feature policy would require coordinated updates here.
