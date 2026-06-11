# Research: sources/bpf-next/lib/crypto/x86/aes-aesni.S

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/x86/aes-aesni.S`
- Purpose: x86 AES-NI implementation of AES-128/AES-256 key expansion plus single-block encrypt/decrypt.
- Important symbols: macros `_prefix_sum`, `_gen_round_key`, `_aes_expandkey_aesni`, `_aes_crypt_aesni`; exported entry points `aes128_expandkey_aesni`, `aes256_expandkey_aesni`, `aes_encrypt_aesni`, `aes_decrypt_aesni`. Read-only constants `.Lmask` and `.Lrcon` support SubBytes/rotation and RCON handling.
- Dependencies/configuration: built for both `__x86_64__` and `__i386__`; depends on Linux `SYM_FUNC_START/END`, `RET`, and AES-NI/SSE instructions.
- Integration role: assembly backend used by `x86/aes.h` when static CPU feature checks and FPU availability allow.
- Risks/study notes: AES-192 is intentionally unsupported in this fast path. Key expansion deliberately avoids `aeskeygenassist` in favor of `aesenclast`; that choice is documented and performance-motivated. The inverse-round-key generation mutates the round-key pointer backward, so callers must treat the output layout as an ABI contract.
