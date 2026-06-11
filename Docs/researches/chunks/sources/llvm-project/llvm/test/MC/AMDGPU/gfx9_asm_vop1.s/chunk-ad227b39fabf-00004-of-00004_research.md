## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx9_asm_vop1.s`

This chunk is an AMDGPU MC assembly regression test for gfx9 VOP1 instruction encoding. It consists of assembly inputs followed by `// CHECK:` expectations that assert canonical printed instruction forms and exact byte encodings.

Important instruction families covered here include `v_rcp_*`, `v_rcp_iflag_f32`, `v_readfirstlane_b32`, `v_rndne_*`, `v_rsq_*`, `v_sat_pk_u8_i16`, `v_screen_partition_4se_b32`, `v_sin_*`, `v_sqrt_*`, `v_swap_b32`, and `v_trunc_*`. The chunk exercises scalar, vector, special, and literal operands: `s1`, `s101`, `v1`, `v255`, `exec_lo/hi`, `flat_scratch_lo/hi`, `vcc_lo/hi`, `m0`, `ttmp15`, `src_execz`, `src_scc`, `src_vccz`, `src_lds_direct`, inline constants, and 32-bit literal immediates.

The main configuration surface is the instruction modifier syntax. For DPP forms, it validates `quad_perm`, `row_mask`, `bank_mask`, `bound_ctrl`, row operations such as `row_bcast`, `row_mirror`, `row_half_mirror`, `row_ror`, `row_shl`, `row_shr`, and wave operations such as `wave_rol`, `wave_ror`, `wave_shl`, `wave_shr`. For SDWA forms, it validates `dst_sel`, `src0_sel`, `dst_unused`, `clamp`, `mul`, `div`, sign/abs modifiers, and special source transforms like `sext(v1)`.

Dependencies visible in the file are LLVM’s MC test conventions and FileCheck-style `CHECK` comments. The exact test driver invocation is not visible in this chunk, but the checks clearly rely on an assembler/disassembler path that emits canonical text plus `encoding: [...]` byte arrays.

Integration-wise, this file protects AMDGPU assembler parsing and binary encoding for gfx9 VOP1 opcodes, especially alternate encodings: plain `_e32`, DPP, and SDWA. It is ABI/binary-tooling relevant because the expected bytes are the contract being tested; changes in operand encoding, literal handling, register numbering, modifier bit layout, or canonical printing should show up as test failures.

Risks and maintenance notes: the file is highly repetitive and likely generated, so hand edits are easy to make inconsistently. Some inputs intentionally canonicalize differently in checks, for example omitted defaults being printed explicitly and `bound_ctrl:0` checking as `bound_ctrl:1`; these should be treated as deliberate parser/printer behavior unless nearby context proves otherwise. The chunk is partial, so target triples, RUN lines, and feature flags are not visible here.

Study notes: read the tests by instruction family, then compare the first four encoding bytes across forms to identify opcode fields, and the later bytes in DPP/SDWA forms to study modifier packing. Pay special attention to operand classes: vector sources often alter the high source bit compared with scalar/special sources, while literal immediates add four trailing bytes.
