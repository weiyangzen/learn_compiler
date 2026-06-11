## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx10_asm_vopc_sdwa.s`

This is an LLVM MC assembler regression test for AMDGPU `gfx1010` VOPC SDWA encodings. The visible chunk tests many `_sdwa` compare instructions under both `+wavefrontsize32` and `+wavefrontsize64`, checking successful machine encodings and expected assembler diagnostics.

Important configuration is in the `RUN:` lines. The file invokes `llvm-mc` with `-triple=amdgcn`, `-mcpu=gfx1010`, and either `-mattr=+wavefrontsize32` or `+wavefrontsize64`. It uses `FileCheck` prefixes `W32`, `W64`, `W32-ERR`, and `W64-ERR`; the error checks use `--implicit-check-not=error:` to ensure only annotated diagnostics appear.

The main symbols are assembly mnemonics rather than code symbols. Visible coverage includes floating-point compare variants such as `v_cmp_f_f32_sdwa`, `v_cmp_lt_f32_sdwa`, `v_cmp_eq_f32_sdwa`, `v_cmp_le_f32_sdwa`, `v_cmp_gt_f32_sdwa`, ordered/unordered forms like `v_cmp_o_f32_sdwa` and `v_cmp_u_f32_sdwa`, negated predicates like `v_cmp_nge_f32_sdwa`, and integer compare variants such as `v_cmp_f_i32_sdwa`, `v_cmp_lt_i32_sdwa`, `v_cmp_eq_i32_sdwa`, `v_cmp_le_i32_sdwa`, `v_cmp_gt_i32_sdwa`, `v_cmp_ne_i32_sdwa`, and `v_cmp_ge_i32_sdwa` beginning near the end of the chunk.

The test systematically contrasts wavefront-size operand rules. In wave64 mode, compare destination operands are scalar register pairs such as `s[6:7]`, `s[8:9]`, `s[100:101]`, and `vcc`; single-register forms are rejected. In wave32 mode, single scalar destinations such as `s6`, `s8`, `s100`, and `vcc_lo` are accepted, while paired destinations are rejected. This validates mode-specific register-class selection and diagnostic behavior.

The SDWA operand modifiers under test include `src0_sel` and `src1_sel` values `DWORD`, `BYTE_0` through `BYTE_3`, and `WORD_0`/`WORD_1`. Floating-point forms also cover source negation and absolute value modifiers like `-v1`, `|v1|`, `-v2`, and `|v2|`. Integer forms cover sign-extension modifiers such as `sext(v1)` and `sext(v2)`. Source operand coverage includes VGPRs, SGPRs, `vcc_lo`, `vcc_hi`, `m0`, `exec_lo`, and `exec_hi`.

Dependencies are LLVM’s AMDGPU assembler parser/encoder, `llvm-mc`, and `FileCheck`. The file integrates into the LLVM MC test suite as ABI/binary-tooling-relevant coverage: it pins exact encoded byte sequences for gfx10 VOPC SDWA instructions and asserts invalid operand diagnostics for the opposite wavefront mode.

Risks are mostly maintenance risks from repetition and exact byte checks. A legitimate encoding-table or operand-validation change can require many synchronized updates. Because the file is generated-looking and highly regular, manual edits are error-prone: a wrong `W32`/`W64` prefix, stale `@LINE-2`, or mismatched diagnostic could silently weaken coverage or make failures hard to interpret. The provided chunk is partial and ends mid-check, so later instructions and final file structure are not visible here.

Study notes: read this as a matrix test. For each mnemonic, compare the accepted wave64 paired-destination form with the accepted wave32 single-destination form, then inspect how source register class, source selection, and SDWA modifiers alter the final encoding bytes. The low-level value of the file is not algorithmic logic but specification-by-test for AMDGPU assembler operand legality and binary encoding.
