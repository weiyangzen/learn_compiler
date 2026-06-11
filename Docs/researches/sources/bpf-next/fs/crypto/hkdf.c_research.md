# Research: sources/bpf-next/fs/crypto/hkdf.c

Source group: `group-003558-c579cd41dcdf`
Grouped report: `Docs/researches/groups/group-003558-c579cd41dcdf_research.md`

## `sources/bpf-next/fs/crypto/hkdf.c`
- Purpose: implements fscrypt’s HKDF-SHA512 extraction and expansion used to derive key identifiers and subkeys from master keys or hardware-derived software secrets.
- Important symbols: `HKDF_HASHLEN`, `fscrypt_init_hkdf()`, `fscrypt_hkdf_expand()`.
- Behavior: `fscrypt_init_hkdf()` performs HKDF-Extract with an all-zero default salt, prepares an `hmac_sha512_key`, and zeroizes the temporary PRK. `fscrypt_hkdf_expand()` prepends `"fscrypt\0"` plus a one-byte context to the caller-provided `info`, then emits RFC 5869-style chained blocks.
- Dependencies: HMAC-SHA512 helpers from the crypto layer and context IDs defined in `fscrypt_private.h`.
- Integration role: foundational KDF used by key addition (`keyring.c`), per-mode/per-file key derivation (`keysetup.c`), key identifiers, dirhash keys, inode hash keys, and hardware-wrapped key separation.
- Risks/study notes: `okmlen > 255 * HASHLEN` only warns rather than failing; callers must ensure output length limits and context uniqueness. Security depends on never reusing HKDF context/info combinations across purposes.
