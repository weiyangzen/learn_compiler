# Research: sources/bpf-next/crypto/krb5/rfc3962_aes.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/rfc3962_aes.c`
- Purpose: declares the AES128/AES256 CTS-HMAC-SHA1 Kerberos enctype descriptors.
- Important symbols: `krb5_aes128_cts_hmac_sha1_96` and `krb5_aes256_cts_hmac_sha1_96` define enctype IDs, checksum type IDs, algorithm names (`krb5enc(hmac(sha1),cts(cbc(aes)))`, `hmac(sha1)`), key/checksum lengths, and bind both to `rfc3961_simplified_profile`.
- Dependencies/integration: pure data tables consumed by `krb5_api.c` and profile helpers. They select AES CTS-CBC for derivation/encryption and HMAC-SHA1 for checksumming.
- Risks/study notes: no executable logic here; the main value is parameterization. Note that checksum length is 12 bytes while key material lengths track AES key size.
