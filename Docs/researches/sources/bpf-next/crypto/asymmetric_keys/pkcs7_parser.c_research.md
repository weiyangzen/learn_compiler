# Research: sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.c`
- Purpose: BER parser and message builder for PKCS#7/CMS SignedData blobs, including certificates, signer infos, content extraction, and authenticated-attribute normalization.
- Important symbols: `struct pkcs7_parse_context` tracks message, current signer, cert cache, and raw issuer/serial/SKID fields; `pkcs7_parse_message()` allocates parse state, decodes with `pkcs7_decoder`, then calls `pkcs7_check_authattrs()`; many `pkcs7_note_*` helpers map OIDs, parse versions, attach certs, record authattrs, and finalize each `pkcs7_signed_info`.
- Dependencies/integration: relies on `x509_cert_parse()` for embedded certificates and on OID registry values for algorithm/content handling; exports `pkcs7_free_message()`, `pkcs7_parse_message()`, and `pkcs7_get_content_data()`.
- Risks: validation is intentionally strict in places, e.g. authenticated-attribute consistency, required attributes, Authenticode-only attributes, and version matching; unsupported OIDs convert to `-ENOPKG` rather than soft fallback; the parser stores many raw pointers into the original blob, so lifetime of input data matters.
- Study notes: `pkcs7_note_signed_info()` is where signer identity gets materialized into `auth_ids`; CMS v1 uses issuer+serial, CMS v3 uses SKID.
