## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx11_asm_vop3_from_vopc-fake16.s`

Partial LLVM MC assembler test for AMDGPU `gfx11`, focused on VOP3/E64 compare instructions derived from VOPC forms. The visible chunk is table-like assembly plus `FileCheck` expectations for successful encodings and operand-validation failures.

Important visible symbols are instruction mnemonics such as `v_cmp_lg_*_e64`, `v_cmp_lt_*_e64`, `v_cmp_ne_*_e64`, `v_cmp_neq_*_e64`, `v_cmp_nge_*_e64`, `v_cmp_ngt_*_e64`, `v_cmp_nle_*_e64`, `v_cmp_nlg_*_e64`, `v_cmp_nlt_*_e64`, `v_cmp_o_*_e64`, `v_cmp_t_*_e64`, and alias-like `v_cmp_tru_f16_e64`. Types covered include `f16`, `f32`, `f64`, signed/unsigned `i16/i32/i64/u16/u32/u64`. Operands exercise scalar destinations, scalar-pair destinations, `vcc`, `vcc_lo`, `vcc_hi`, `exec`, `exec_lo`, `exec_hi`, `m0`, `null`, `src_scc`, `ttmp`, scalar registers, vector registers, immediates, abs/neg modifiers, and `clamp`.

Dependencies are LLVM’s MC test infrastructure and `FileCheck` prefixes visible in comments: `GFX11`, `W32`, `W64`, `W32-ERR`, and `W64-ERR`. The test encodes ISA behavior through expected byte sequences like `encoding: [...]` and diagnostic patterns such as `error: invalid operand for instruction`.

Integration role: this is a regression/coverage test for AMDGPU assembler parsing, operand class selection, wave32 vs wave64 destination legality, alias canonicalization, and exact binary encoding for VOP3 compare instructions on gfx11. The repeated pattern checks that 32-bit condition mask destinations are accepted under `W32` and rejected under `W64`, while paired destinations such as `s[10:11]`, `ttmp[14:15]`, and `vcc` are accepted under `W64` and rejected under `W32`.

Risks: because the file is highly generated/repetitive, small mechanical changes can silently desynchronize mnemonic, operand, expected diagnostic column, or byte encoding. The chunk starts and ends mid-file, so RUN lines, full prefix definitions, and generation source are not visible. Diagnostic column expectations differ by mnemonic length, for example `:18:`, `:19:`, and `:17:`, making alias or spelling edits especially fragile.

Study notes: read this as an assembler ABI/encoding matrix rather than hand-written logic. The main facts encoded here are operand-width legality by wave mode, exact opcode nibble changes across comparison predicates/types, immediate literal emission for values like `0xfe0b` and `0xaf123456`, and canonical output for aliases such as `v_cmp_tru_f16_e64` printing as `v_cmp_t_f16_e64`.
