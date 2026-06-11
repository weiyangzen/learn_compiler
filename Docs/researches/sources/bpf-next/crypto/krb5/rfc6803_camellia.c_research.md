# Research: sources/bpf-next/crypto/krb5/rfc6803_camellia.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/krb5/rfc6803_camellia.c`
- Purpose: implements the RFC 6803 Camellia Kerberos profile, especially the `KDF-FEEDBACK-CMAC` derivation and PRF, then declares Camellia enctype descriptors.
- Important symbols: `rfc6803_calc_KDF_FEEDBACK_CMAC()` repeatedly computes `CMAC(key, K(i-1) | i | constant | 0x00 | k)` until enough bytes are produced; `rfc6803_calc_PRF()` derives `Kp` from `"prf"` and then CMACs the input string; `rfc6803_crypto_profile` reuses RFC 3961 AEAD/MIC helpers but swaps in the CMAC-based derivation functions.
- Dependencies/integration: depends on keyed shash CMAC, the shared authenc/checksum packaging helpers, and the Kerberos profile contract.
- Risks/study notes: this file mixes new derivation logic with reused transport/MIC framing. The most important thing to study is how the CMAC-based KDF replaces the RFC 3961 DK path while leaving the outer buffer format unchanged.
