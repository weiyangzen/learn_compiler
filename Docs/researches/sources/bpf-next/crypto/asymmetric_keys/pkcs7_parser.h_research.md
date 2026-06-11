# Research: sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.h

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/pkcs7_parser.h`
- Purpose: local data-model header for parsed PKCS#7 messages and signer-info records.
- Important symbols: `struct pkcs7_signed_info` stores signer linkage, authenticated-attribute bitset, optional signing time, embedded `public_key_signature`, and flags like `unsupported_crypto` / `blacklisted`; `struct pkcs7_message` stores cert lists, revocation list, version, authattrs state, and content payload metadata.
- Dependencies/integration: includes `<crypto/pkcs7.h>` and `x509_parser.h`; used by parsing, trust validation, and signature verification units.
- Risks: fields like `authattrs`, `msgdigest`, and `data` are pointer/length pairs into external buffers, not owned copies.
- Study notes: the bit indices (`sinfo_has_*`) explain later checks in `pkcs7_verify.c` and parser attribute handlers.
