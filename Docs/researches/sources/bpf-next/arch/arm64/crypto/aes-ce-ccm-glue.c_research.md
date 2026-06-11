# Research: sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-glue.c

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-glue.c`
Purpose: C glue layer that exposes AES-CCM as a Linux AEAD algorithm backed by the assembly core. It handles key setup, IV/CTR formatting, AAD MACing, scatterwalk/skcipher walking, and tag verification.

Important symbols/configuration: `num_rounds()`, `ccm_setkey()`, `ccm_setauthsize()`, `ccm_init_mac()`, `ce_aes_ccm_auth_data()`, `ccm_calculate_auth_mac()`, `ccm_encrypt()`, `ccm_decrypt()`, and `ccm_aes_alg`. It depends on `crypto_aes_ctx`, `ce_aes_expandkey`, `ce_aes_mac_update`, `skcipher_walk_aead_*`, scatterwalk helpers, and `scoped_ksimd()` for safe SIMD use in kernel context.

Integration role: registers `ccm(aes)` with priority 300 if CPU feature `AES` is present. Risks/study notes: correctness hinges on IV formatting (`L` field validation, message length encoding), AAD length-tag encoding, and final tag compare with `crypto_memneq`. One visible policy choice is that `setauthsize` accepts any even size `>= 4`; upper bound is enforced structurally by `maxauthsize = AES_BLOCK_SIZE`.
