## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx12_asm_vopc_t16_promote.s`

This chunk is an LLVM MC regression test for AMDGPU GFX12 VOPC `f16` compare assembly, focused on 16-bit lane suffix promotion and exact binary encodings. It verifies both accepted encodings and rejected operand forms under separate check prefixes: `W32`, `W64`, `W32-ERR`, and `W64-ERR`.

Important visible instruction families are `v_cmp_nlg_f16`, `v_cmp_nlt_f16`, `v_cmp_o_f16`, and `v_cmp_u_f16`. Each is tested with `vcc` or `vcc_lo` destinations, VGPR operands using `.h` and `.l` lane suffixes, boundary register numbers such as `v1`, `v127`, `v128`, and `v255`, and source operands `vcc_hi` / `vcc_lo`. The expected normalized forms include `_e64` and `_e64_dpp` variants.

The test checks lane-selection lowering through `op_sel`: `.h` operands produce forms like `op_sel:[1,1,0]`, while `.l` operands generally omit it. DPP variants are covered through `dpp8:[7,6,5,4,3,2,1,0]` and `quad_perm:[3,2,1,0]`, with expected `row_mask:0xf` and `bank_mask:0xf` defaults for `quad_perm`.

Dependencies are LLVM’s lit/FileCheck-style MC test infrastructure and the AMDGPU assembler/parser/encoder. The comments encode both diagnostic expectations and exact emitted byte sequences, making this a binary-tooling-sensitive test.

Integration role: this guards AMDGPU operand validation differences between wave32 and wave64 forms. In this chunk, `vcc` destinations are accepted for `W64` and rejected for `W32`, while `vcc_lo` destinations are accepted for `W32` and rejected for `W64`.

Risks: the file is highly repetitive and likely generated, so manual edits can easily introduce inconsistent encodings or stale line-relative diagnostics like `:[[@LINE-1]]`. Exact byte checks are intentionally brittle: any legitimate encoding change must update many expectations together. The chunk starts mid-file, so run lines, target attributes, and generation provenance are not visible here.
