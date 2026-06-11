# Research: sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned.S`
Purpose: vectorized AES ECB/CBC/CBC-CTS backend using only `Zvkned`.

Important symbols/configuration: exported `aes_ecb_encrypt/decrypt_zvkned`, `aes_cbc_encrypt/decrypt_zvkned`, `aes_cbc_cts_crypt_zvkned`; macros `aes_ecb_crypt`, `aes_cbc_encrypt`, `aes_cbc_decrypt`, and complex CTS encrypt/decrypt paths.

Dependencies/integration: shared macro file for rounds; called by glue code for block modes. CBC decrypt uses vectorized parallel decrypt with shifted previous-ciphertext vectors; CTS function takes boolean `enc`.

Risks: CTS code is delicate, especially single-block and partial-tail cases, plus in-place operation ordering. CBC decrypt fixes last blocks differently for block-aligned vs non-aligned cases.

Study notes: comments document the CS3 ciphertext-stealing formulas; those are the right anchor when verifying behavior.
