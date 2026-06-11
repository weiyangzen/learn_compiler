# Research: sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-core.S

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/crypto/aes-ce-ccm-core.S`
Purpose: ARMv8 Crypto Extensions assembly core for AES-CCM encrypt/decrypt. It performs combined counter-mode payload processing and CBC-MAC maintenance using NEON/AES instructions.

Important symbols/configuration: macros `load_round_keys`, `dround`, `aes_encrypt`, and `aes_ccm_do_crypt` implement the hot path. Exported entry points are `ce_aes_ccm_encrypt` and `ce_aes_ccm_decrypt`; `ce_aes_ccm_crypt_tail` handles partial trailing blocks with a permutation table in `.rodata`. The code uses `aese`/`aesmc`, stores MAC state in `v0`, counter block in `v1`, and supports an optional `final_iv` path for tag finalization.

Dependencies/integration: includes `linux/linkage.h` and `asm/assembler.h`; called from the C glue with round keys, rounds, MAC buffer, mutable counter IV, and optional final IV. Risks/study notes: tail handling is the tricky part, especially the endian-sensitive counter updates and partial-block permutation logic. The control flow also relies on the final round key cancellation property in CCM tag processing, which is subtle but documented in comments.
