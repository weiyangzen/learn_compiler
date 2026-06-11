## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_dpp16_from_vopc-fake16.s`

This chunk is an LLVM MC AMDGPU assembly regression test fragment. It checks `gfx11` VOP3 DPP16 compare encodings for many VOPC-derived mnemonics, including integer, unsigned, and floating compare forms such as `v_cmp_lt_*`, `v_cmp_ne_*`, `v_cmp_neq_*`, `v_cmp_nge_*`, `v_cmp_ngt_*`, `v_cmp_nle_*`, `v_cmp_nlg_*`, `v_cmp_nlt_*`, `v_cmp_o_*`, `v_cmp_t_*`, `v_cmp_tru_*`, and `v_cmp_u_*`.

Important visible patterns:

- Uses FileCheck-style prefixes: `W32`, `W64`, `W32-ERR`, `W64-ERR`, and `GFX11`.
- Verifies exact encoded byte sequences for accepted instructions.
- Verifies invalid operand diagnostics with `:[[@LINE-n]]:<col>: error: invalid operand for instruction`.
- Exercises wave32 vs wave64 destination register legality:
  - Wave32 accepts scalar single-register destinations like `s5`, `s105`, `vcc_lo`, `vcc_hi`, `ttmp15`.
  - Wave64 accepts pair destinations like `s[10:11]`, `s[104:105]`, `vcc`, `ttmp[14:15]`.
  - The opposite form is expected to fail.
- `null` destination cases are accepted under `GFX11`.
- DPP controls covered include `quad_perm`, `row_mirror`, `row_half_mirror`, `row_shl`, `row_shr`, `row_ror`, `row_share`, `row_xmask`, `row_mask`, `bank_mask`, `bound_ctrl`, and `fi`.
- Floating compare forms also test source modifiers such as `|v1|`, `-v2`, `-|v255|`, and `clamp`.
- `v_cmp_tru_*` inputs are expected to print canonically as `v_cmp_t_*`, showing alias handling in the assembler/disassembler path.

Dependencies are the LLVM MC test infrastructure and AMDGPU assembler/parser/encoder behavior. The visible file relies on FileCheck-compatible comments and exact diagnostic line tracking; the chunk does not show the `RUN:` lines or target feature setup, so those should not be assumed beyond the check prefixes present here.

Integration role: this is a dense ABI/binary-tooling regression fixture for AMDGPU instruction syntax validation and byte-level encoding stability. It protects operand-class selection, wave-size-specific destination validation, DPP control encoding, FP modifier encoding, alias canonicalization, and error reporting.

Risks and study notes: the test is highly repetitive and likely generated, so small semantic changes in register classes, DPP operand parsing, canonical mnemonic printing, or encoding tables can create many failures. The `@LINE` diagnostics are fragile when editing nearby lines. Exact byte checks are valuable but make intentional encoding/table changes noisy. The chunk begins mid-instruction, so full-file structure and invocation context are not visible here.
