# Research: sources/bpf-next/crypto/asymmetric_keys/x509_cert_parser.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/x509_cert_parser.c`
- Purpose: full X.509 parser that builds `struct x509_certificate`, extracts public key material, signature parameters, names, validity times, extensions, and authority identifiers.
- Important symbols: `x509_cert_parse()` allocates `x509_certificate`, `public_key`, `public_key_signature`, and parse context, BER-decodes the cert, optionally decodes AuthorityKeyIdentifier with `x509_akid_decoder`, copies key/params, derives signature params via `x509_get_sig_params()`, builds issuer+serial ID, and checks self-signedness; many `x509_note_*` callbacks process OIDs, names, signature algorithms, subject keys, extensions, and times.
- Dependencies/integration: relies on generated ASN.1 decoders (`x509.asn1.h`, `x509_akid.asn1.h`), OID registry, and helpers declared in `x509_parser.h` / implemented in `x509_public_key.c`.
- Risks: parser accepts only enumerated public-key and signature algorithms; many fields are validated narrowly (BIT STRING format, extension layouts, time formats, AlgorithmIdentifier consistency), so malformed-but-tolerated-by-other-stacks certs may be rejected.
- Study notes: extension handling here directly sets `KEY_EFLAG_*` policy bits used later by restriction code.
