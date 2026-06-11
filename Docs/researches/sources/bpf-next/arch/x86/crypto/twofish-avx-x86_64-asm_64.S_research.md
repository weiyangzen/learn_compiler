# Research: sources/bpf-next/arch/x86/crypto/twofish-avx-x86_64-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/twofish-avx-x86_64-asm_64.S`
Purpose: 8-way AVX/XMM Twofish implementation with ECB encrypt/decrypt and CBC decrypt wrappers.

Important symbols/configuration: internal cores `__twofish_enc_blk8` and `__twofish_dec_blk8`; exported wrappers `twofish_ecb_enc_8way`, `twofish_ecb_dec_8way`, `twofish_cbc_dec_8way`. Hard-coded context offsets (`s0..s3`, `w`, `k`) describe Q-table, whitening keys, and round subkeys. Round logic is built from lookup-heavy macros `G`, `encrypt_round/decrypt_round`, `encrypt_cycle/decrypt_cycle`, with transpose-based block packing.

Dependencies/integration: includes [glue_helper-asm-avx.S] for loads/stores/CBC chaining. Context layout must match `struct twofish_ctx`.

Risks/study notes: output block order changes across encryption/decryption cores and wrappers correct it at store time. Table lookups dominate the design, so cache behavior matters more than pure SIMD width.
