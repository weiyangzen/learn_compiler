# Research: sources/bpf-next/crypto/ecdsa-x962.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ecdsa-x962.c`
- Purpose: signature-format adapter template for ASN.1/X9.62 ECDSA signatures.
- Important symbols/configuration: `ecdsa_x962_signature_ctx` accumulates decoded `r`/`s`; `ecdsa_get_signature_rs()` handles optional leading zero bytes for positive ASN.1 INTEGERs; `ecdsa_x962_verify()` BER-decodes with `ecdsasignature_decoder` and forwards `ecdsa_raw_sig` to a spawned child ECDSA verifier.
- Dependencies/integration: depends on generated ASN.1 decoder tables from `ecdsasignature.asn1.h`, core ECC byte-to-limb conversion, and the sig template/spawn API.
- Risks/study notes: `max_size()` explicitly models ASN.1 length overhead and special-cases P-521; malformed INTEGER padding is rejected; useful boundary file for consumers that accept RFC5480/X.509-style signatures but want to reuse raw ECDSA verification.
