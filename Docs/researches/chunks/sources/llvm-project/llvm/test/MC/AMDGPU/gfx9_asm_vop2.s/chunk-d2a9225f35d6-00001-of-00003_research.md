## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop2.s`

**Purpose:** LLVM MC regression test for AMDGPU `gfx900` VOP2 assembly encoding. The visible chunk feeds assembly to `llvm-mc` and checks exact emitted instruction bytes with `FileCheck`.

**Configuration:** The test command is:

```
// RUN: llvm-mc -triple=amdgcn -mcpu=gfx900 -show-encoding %s | FileCheck %s
```

This makes the file a binary-encoding contract for the AMDGCN assembler, not a runtime program.

**Important coverage:** The chunk tests many VOP2 mnemonics and operand forms, including `v_cndmask_b32`, `v_add_f32`, `v_sub_f32`, `v_subrev_f32`, `v_mul_*`, min/max variants, shifts, bitwise ops, carry/borrow forms, f16/u16/i16 variants, `v_madmk_*`, and `v_madak_*`. It also covers SDWA and DPP suffixed encodings such as `_sdwa` and `_dpp`.

**Operand/encoding cases:** The test systematically varies destination/source registers (`v5`, `v255`, `v1`, `v2`, `s1`, `s101`) and special registers/sources such as `flat_scratch_lo`, `flat_scratch_hi`, `vcc_lo`, `vcc_hi`, `ttmp15`, `m0`, `exec_lo`, `exec_hi`, `src_vccz`, `src_execz`, `src_scc`, and `src_lds_direct`. It also validates inline constants and literal constants, including integer, floating, 16-bit, and 32-bit immediates. Literal encodings are checked in little-endian byte order.

**SDWA/DPP details:** SDWA tests cover `dst_sel`, `dst_unused`, `src0_sel`, `src1_sel`, `clamp`, `mul`, `div`, source modifiers like `-v1`, `|v1|`, and `sext(v1)`. DPP tests cover `quad_perm`, `row_mirror`, `row_half_mirror`, `row_bcast`, `wave_*`, `row_*`, `row_mask`, `bank_mask`, and `bound_ctrl`.

**Dependencies/integration role:** This file depends on LLVM’s lit/FileCheck test infrastructure, `llvm-mc`, and AMDGPU target encoding support. It integrates as an MC-layer assembler encoding regression test under `llvm/test/MC/AMDGPU`.

**Risks:** The checks are intentionally brittle: any legitimate encoding change, operand parser change, default modifier change, or register-numbering adjustment requires updating many exact byte arrays. Because this is a partial chunk ending mid-test, later coverage and any negative/error tests are not visible here.

**Study notes:** Read this as a table of assembler surface syntax to machine encoding. The repeated patterns make it useful for learning AMDGPU operand encoding classes, literal handling, and how SDWA/DPP modifier bits are packed.
