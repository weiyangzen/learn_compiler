# Research: sources/bpf-next/arch/x86/crypto/aes-gcm-vaes-avx2.S

Source group: `group-000903-59df2e3c82ea`
Grouped report: `Docs/researches/groups/group-000903-59df2e3c82ea_research.md`

## `sources/bpf-next/arch/x86/crypto/aes-gcm-vaes-avx2.S`
- Purpose: x86_64 AES-GCM fast path for `VAES + VPCLMULQDQ + AVX2`, covering key precompute, AAD GHASH update, CTR-mode encrypt/decrypt update, and final tag generation/verification.
- Important symbols/config: `.Lgfpoly`, `.Lgfpoly_and_internal_carrybit`, `.Lbswap_mask`, `.Lctr_pattern`, `OFFSETOF_*` constants for `struct aes_gcm_key_vaes_avx2`, and macro families `_ghash_*`, `_aes_gcm_update`, `_aes_gcm_final`. GHASH stores `H^8..H^1` plus reordered `h_powers_xored` for Karatsuba multiplication.
- Dependencies/integration: includes `<linux/linkage.h>` and exports `aes_gcm_precompute_vaes_avx2`, `aes_gcm_aad_update_vaes_avx2`, `aes_gcm_{enc,dec}_update_vaes_avx2`, `aes_gcm_{enc,dec}_final_vaes_avx2`. The layout assumptions match the glue file’s `static_assert`s and dispatch logic.
- Implementation role: AVX2 version is the mid-tier GCM backend for CPUs with VAES but without desirable AVX512 use. It interleaves AES rounds with GHASH, uses 4x vector GHASH for bulk input, and has careful tail logic for `1..31` byte fragments via `_load_partial_block` / `_store_partial_block`.
- Risks/study notes: this file is highly layout-coupled to C structs and CPU feature selection; tail paths are the hardest part to audit because they mix partial CTR XOR, GHASH padding, and different encrypt/decrypt dataflow. Constant-time tag verification is implemented in assembly, but correctness depends on the byte-selection masks and exact taglen constraints enforced by higher layers.
