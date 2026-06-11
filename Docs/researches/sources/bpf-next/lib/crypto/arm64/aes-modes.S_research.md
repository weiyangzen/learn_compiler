# Research: sources/bpf-next/lib/crypto/arm64/aes-modes.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/aes-modes.S`
- Purpose: shared AES chaining-mode wrappers parameterized by either CE or NEON block primitives.
- Important symbols: exported mode entry points such as `aes_ecb_encrypt/decrypt`, `aes_cbc_*`, `aes_ctr_encrypt`, `aes_xctr_encrypt`, `aes_xts_*`, `aes_cbc_cts_*`, `aes_essiv_cbc_*`, and conditional `aes_mac_update`; `.Lcts_permute_table` supports CTS and tail handling.
- Dependencies/config: included by `aes-ce.S` and `aes-neon.S`; behavior depends on macros like `enc_prepare`, `decrypt_block4x`, `xts_load_mask`, and `MAX_STRIDE`.
- Integration role: common mode logic layer that reuses different block backends without duplicating mode code.
- Risks: tail handling in CTR/XCTR and CTS intentionally performs overlapping loads/stores and assumes temporary-buffer semantics for `<16` bytes. These assumptions must match higher-level callers exactly.
- Study notes: this file is where most user-visible AES behavior lives; the CE/NEON files mostly decide how a single block or a small batch is transformed.
