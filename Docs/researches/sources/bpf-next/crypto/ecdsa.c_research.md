# Research: sources/bpf-next/crypto/ecdsa.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecdsa.c`
- Purpose: core generic ECDSA verification implementations for NIST P-192/P-256/P-384/P-521 plus registration of the `x962` and `p1363` signature-format templates.
- Important symbols/configuration: `ecc_ctx` holds selected curve and parsed uncompressed public point; `_ecdsa_verify()` performs standard `s^-1`, `u1`, `u2`, and `u1G + u2Q` checks using `ecc_point_mult_shamir()`; `ecdsa_set_pub_key()` accepts only uncompressed RFC5480 public keys starting with byte `0x04`.
- Dependencies/integration: built directly on ECC core arithmetic, signature API, SHA-512 digest-size upper bound declaration, and external template objects `ecdsa_x962_tmpl` / `ecdsa_p1363_tmpl`.
- Risks/study notes: verification truncates the digest to curve byte length before conversion, matching common ECDSA practice; P-192 registration is conditional because FIPS mode may refuse the curve; read with the two template files to separate math from encoding concerns.
