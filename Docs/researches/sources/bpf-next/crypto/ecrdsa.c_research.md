# Research: sources/bpf-next/crypto/ecrdsa.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecrdsa.c`
- Purpose: generic EC-RDSA verifier for Russian GOST-style elliptic-curve signatures, including BER public-key parsing and curve/digest OID selection.
- Important symbols/configuration: `ecrdsa_ctx` stores algorithm OIDs, selected curve, digest metadata, and parsed public point; `ecrdsa_set_pub_key()` decodes SubjectPublicKeyInfo plus trailing parameters blob, maps OIDs to digest and curve, and parses the raw little-endian public key; `ecrdsa_verify()` implements the scheme’s `e`, `v=e^-1`, `z1`, `z2`, and Shamir multiplication check.
- Dependencies/integration: depends on generated ASN.1 decoders (`ecrdsa_params.asn1.h`, `ecrdsa_pub_key.asn1.h`), OID registry lookups, Streebog digest sizing constants, and GOST curve constants from `ecrdsa_defs.h`.
- Risks/study notes: verification requires digest length, curve size, and signature size to align exactly at 256 or 512 bits; public-key validation is partial only; key parsing assumes extra parameter data is laid out immediately after the BER key buffer, which is a format detail worth following carefully.
