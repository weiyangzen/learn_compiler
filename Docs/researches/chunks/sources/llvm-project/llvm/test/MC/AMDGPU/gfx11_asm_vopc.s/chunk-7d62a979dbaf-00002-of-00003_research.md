## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vopc.s`

This chunk is part of an LLVM MC assembler/disassembler test for AMDGPU `gfx11` VOPC compare instructions. It validates both accepted encodings and rejected operand forms across wave32 and wave64 modes using FileCheck-style prefixes `W32`, `W64`, `W32-ERR`, and `W64-ERR`.

Important visible instruction families include `v_cmp_le_*`, `v_cmp_lg_*`, `v_cmp_lt_*`, `v_cmp_ne_*`, `v_cmp_neq_*`, `v_cmp_nge_*`, `v_cmp_ngt_*`, `v_cmp_nle_*`, `v_cmp_nlg_*`, `v_cmp_nlt_*`, and `v_cmp_o_*`, across `f16`, `f32`, `f64`, `i16`, `i32`, `i64`, `u16`, `u32`, and `u64` variants. The tests mainly exercise `_e32` encodings, even when the source mnemonic omits the suffix.

The key configuration axis is destination mask width. In wave32 mode, `vcc_lo` destinations are accepted and `vcc` destinations are rejected. In wave64 mode, the inverse is tested: `vcc` destinations are accepted and `vcc_lo` destinations are rejected. This chunk repeatedly checks that mode-specific operand validation emits `error: operands are not valid for this GPU or mode` for the invalid side.

Operand coverage is broad: VGPRs such as `v1`, `v127`, `v255`, register pairs like `v[1:2]` and `v[254:255]`, SGPRs and SGPR pairs, `vcc_lo`, `vcc_hi`, `vcc`, `ttmp15`, `ttmp[14:15]`, `m0`, `exec_lo`, `exec_hi`, `exec`, `null`, inline constants like `-1` and `0.5`, special source `src_scc`, and literal immediates such as `0xfe0b`, `0x3800`, and `0xaf123456`. For literal operands, expected encodings include trailing 32-bit literal words in little-endian byte order.

Dependencies are implicit LLVM test infrastructure: the assembler must parse AMDGPU syntax, select gfx11 VOPC encodings, enforce wave mode register legality, and produce diagnostics matching FileCheck line-relative assertions like `:[[@LINE-1]]:1:`. The comments are not explanatory prose; they are executable test expectations.

Integration role: this file protects the AMDGPU MC layer against regressions in operand parsing, mode legality checks, and binary encoding for VOPC compare instructions. It is ABI/binary-tooling-relevant because the expected byte arrays lock down exact machine-code encodings.

Risks and study notes: the file is highly repetitive, so bulk generation or mechanical edits are likely involved; small inconsistencies in prefix, line offset, destination register, or literal encoding can silently weaken test coverage. When studying or modifying it, compare instruction opcode byte patterns, destination legality, and literal placement rather than reading each case as unique logic.
