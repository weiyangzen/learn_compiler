# Research: sources/bpf-next/arch/x86/crypto/sm4-aesni-avx2-asm_64.S

Source group: `group-000905-4530d34072be`
Grouped report: `Docs/researches/groups/group-000905-4530d34072be_research.md`

## `sources/bpf-next/arch/x86/crypto/sm4-aesni-avx2-asm_64.S`
Purpose: AVX2/AES-NI SM4 batch engine for 16-block CTR and CBC decrypt operations plus internal 16-block core.

Important symbols/configuration: internal core `__sm4_crypt_blk16`; exported helpers `sm4_aesni_avx2_ctr_enc_blk16` and `sm4_aesni_avx2_cbc_dec_blk16`. Like the AVX file, it uses affine transforms around AES instructions, but handles YMM lanes and explicit extraction/insertion because `vaesenclast` works on XMM lanes.

Dependencies/integration: used by AVX2 glue for CTR/CBC; reuses the same round-key layout and transform tables as the AVX version. Includes careful CTR increment logic with fast-path low-64-bit carry avoidance and slow-path full 128-bit increment.

Risks/study notes: mixed XMM/YMM handling makes the code harder to audit than the AVX version. The carry-handling split in CTR is a likely hotspot for subtle bugs and worth focused study.
