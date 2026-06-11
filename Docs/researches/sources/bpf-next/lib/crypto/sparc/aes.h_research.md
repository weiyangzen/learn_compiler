# Research: sources/bpf-next/lib/crypto/sparc/aes.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/sparc/aes.h`
- Purpose: SPARC64 AES dispatch and key-preparation layer using crypto opcodes when available.
- Important symbols/config: static key `have_aes_opcodes`; exported asm entry points; `aes_preparekey_arch()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, `aes_mod_init_arch()`.
- Dependencies/integration: depends on SPARC crypto capability bits (`HWCAP_SPARC_CRYPTO`, `CFR_AES`), generic AES expand/encrypt/decrypt helpers, and the asm functions in `aes_asm.S`.
- Risks: opcode path requires 4-byte alignment, using bounce buffers otherwise; inverse key schedule storage is intentionally skipped on the accelerated path, so callers must not assume `inv_k` was populated.
- Study notes: the arch layer abstracts both single-block AES and mode helpers over one round-key layout used by both encrypt and decrypt asm.
