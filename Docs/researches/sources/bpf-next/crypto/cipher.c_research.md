# Research: sources/bpf-next/crypto/cipher.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/cipher.c`
- Core helper layer for single-block `crypto_cipher` users. It validates key size in `crypto_cipher_setkey()`, handles unaligned key buffers via `setkey_unaligned()`, wraps encrypt/decrypt-one operations with temporary aligned storage in `cipher_crypt_one()`, and provides `crypto_clone_cipher()` for state cloning when the algorithm has no `cra_init`.
- Integration is internal Crypto API plumbing, exported in the `CRYPTO_INTERNAL` namespace for other wrappers/modes. Risks/study notes: alignment handling is performance-motivated but security-relevant, cloning is intentionally limited, and callers rely on these helpers to hide arch-specific alignment constraints.
