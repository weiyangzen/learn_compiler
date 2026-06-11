# Research: sources/bpf-next/crypto/krb5/rfc8009_aes2.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/rfc8009_aes2.c`
- Purpose: implements RFC 8009 AES with HMAC-SHA2 Kerberos profile, including HMAC-SHA2 KDF/PRF and slightly different AEAD associated-data handling.
- Important symbols: `rfc8009_calc_KDF_HMAC_SHA2()` computes `HMAC(key, 0x00000001 | label | 0x00 | context | k)` and truncates; `rfc8009_calc_Ke()` and `rfc8009_calc_Ki()` specialize output lengths for encryption and checksum keys; `rfc8009_encrypt()`/`decrypt()` differ from RFC 3961 by prepending the starting IV as associated data to the AEAD request; the enctype descriptors bind AES128/SHA256 and AES256/SHA384 parameter sets.
- Dependencies/integration: depends on authenc AEADs, HMAC-SHA256/SHA384 shash transforms, and shared helpers from `rfc3961_simplified.c`.
- Risks/study notes: the AEAD wrapper behavior is the key difference from older Kerberos profiles, not just the hash algorithm. Also note the descriptor fields: `cksum_len` is 16 or 24 bytes, while `prf_len` expands to 32 or 48 bytes for SHA-256/SHA-384.
