# Research: sources/bpf-next/crypto/chacha20poly1305.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/chacha20poly1305.c`
- Implements RFC7539-style ChaCha20-Poly1305 AEAD templates `rfc7539` and `rfc7539esp`. The flow is explicit: optionally encrypt/decrypt payload with ChaCha (`chacha_encrypt()`/`decrypt()`), derive the one-time Poly1305 key by running block counter 0 (`poly_genkey()`), hash AAD/ciphertext in `poly_hash()`, and append or verify the 16-byte tag.
- Integration is via AEAD template composition over a ChaCha skcipher plus the named Poly1305 dependency check. Risks/study notes: `assoclen` is adjusted for the ESP 8-byte IV variant, tag verification happens after decryption in the async path, and the implementation reuses request memory aggressively through a packed request context.
