# Research: sources/bpf-next/arch/arm/crypto/aes-neonbs-glue.c

Source group: `group-000691-17593253fe06`
Grouped report: `Docs/researches/groups/group-000691-17593253fe06_research.md`

## `sources/bpf-next/arch/arm/crypto/aes-neonbs-glue.c`
Purpose: CryptoAPI glue for bit-sliced NEON AES.

Important symbols/configuration: `struct aesbs_ctx` stores converted round keys; `aesbs_setkey()` converts a standard expanded key with `aesbs_convert_key()`. Algorithms registered: ECB/CBC/CTR/XTS with priority `250`; CBC encryption and XTS ciphertext-stealing fallback use scalar AES library helpers (`aes_encrypt/aes_decrypt`) where the bit-sliced core is less suitable.

Dependencies/integration: Uses NEON availability check `elf_hwcap & HWCAP_NEON`, `skcipher_walk`, and XTS key verification.

Risks/study notes: Hybrid design is important: not every mode/direction is fully bit-sliced. Performance and side-channel properties differ between fast paths and scalar fallbacks, especially CBC encrypt and final XTS CTS block handling.
