# Research: sources/bpf-next/include/crypto/aes.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/aes.h`
Purpose: common AES constants, prepared-key structures, arch-specific key storage formats, generic key expansion APIs, and block/mode helper declarations. Key symbols/config: key/block-size macros, `aes_enckey` vs `aes_key`, `crypto_aes_ctx`, `aes_check_keylen()`, `aes_{preparekey,prepareenckey,encrypt,decrypt}()`, and many arch-specific assembly entry points gated by `CONFIG_*`. Dependencies/integration: core building block for many symmetric modes and higher-level constructions; architecture-specific unions allow backend implementations to replace the default round-key representation. Risks/study notes: callers are responsible for zeroizing raw/prepared keys after use, and decryption support requires `struct aes_key` rather than `struct aes_enckey`; the transparent-union `aes_encrypt_arg` is a notable API convenience.
