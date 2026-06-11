# Research: sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_keys.c

Source group: `group-004143-26991639d40e`
Grouped report: `Docs/researches/groups/group-004143-26991639d40e_research.md`

## `sources/bpf-next/net/sunrpc/auth_gss/gss_krb5_keys.c`
- Purpose: Kerberos key-derivation implementations for RFC 3961, RFC 6803, and RFC 8009 enctypes.
- Important symbols/config:
  - `krb5_nfold()`: RFC 3961 n-fold primitive, exported for KUnit.
  - `krb5_DK()` and `krb5_derive_key_v2()`: classic derive-key path for AES-SHA1 profiles.
  - `krb5_kdf_feedback_cmac()`: Camellia/CMAC feedback-mode KDF.
  - `krb5_kdf_hmac_sha2()`: SP800-108 HMAC-based KDF for AES/SHA2 profiles.
- Dependencies: kernel crypto shash/skcipher APIs, `lcm()`, XDR netobj buffers, internal enctype metadata.
- Integration role: fills the `derive_key` slot in `gss_krb5_enctype`; import code uses it to instantiate all encrypt/sign/integrity subkeys.
- Risks:
  - Length assumptions are strict; several helpers reject unexpected key sizes.
  - Some comments explicitly note current implementation assumptions, such as KDF MAC matching checksum algorithm.
  - Sensitive intermediate key material must be wiped; this file uses `kfree_sensitive` and stack zeroing in key places.
- Study notes: map usage constants (`KG_USAGE_*` + seed byte) to output subkeys `Kc`, `Ke`, and `Ki`.
