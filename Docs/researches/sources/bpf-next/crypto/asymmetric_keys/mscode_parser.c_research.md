# Research: sources/bpf-next/crypto/asymmetric_keys/mscode_parser.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/mscode_parser.c`
- Purpose: parses Microsoft Authenticode “Individual Code Signing” content embedded inside PKCS#7-signed PE files.
- Important symbols: `mscode_parse()` feeds BER-decoded content into the generated `mscode_decoder`; `mscode_note_content_type()` accepts either `OID_msPeImageDataObjId` or the historical pesign bug OID; `mscode_note_digest_algo()` maps content digest OIDs to hash names; `mscode_note_digest()` stores the expected PE digest.
- Dependencies/integration: writes into `struct pefile_context` from `verify_pefile.h`; uses OID utilities and ASN.1 decoder output from `mscode.asn1.h`.
- Risks: only a fixed set of digest OIDs is supported; unsupported/unknown OIDs lead to `-ENOPKG` or `-EBADMSG`; `mscode_note_digest()` allocates and stores digest bytes, so caller cleanup matters.
- Study notes: this file validates the Authenticode metadata, not the PE image bytes themselves; actual file hashing happens later in `verify_pefile.c`.
