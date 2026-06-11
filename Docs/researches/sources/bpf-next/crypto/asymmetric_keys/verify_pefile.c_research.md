# Research: sources/bpf-next/crypto/asymmetric_keys/verify_pefile.c

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/verify_pefile.c`
- Purpose: verifies Authenticode signatures on PE binaries by parsing PE structure, extracting embedded PKCS#7, parsing Microsoft code-signing metadata, hashing canonical PE contents, and validating trust.
- Important symbols: `pefile_parse_binary()` validates DOS/NT headers, optional header type, checksum field, certificate directory, and section table; `pefile_strip_sig_wrapper()` removes `WIN_CERTIFICATE` framing and checks PKCS#7 shape; `pefile_digest_pe_contents()` hashes headers and canonically ordered sections while skipping checksum and cert table; `verify_pefile_signature()` orchestrates parse -> PKCS#7 verify -> PE digest compare.
- Dependencies/integration: uses `verify_pkcs7_signature()` with callback `mscode_parse`, PE structs from `<linux/pe.h>`, and `crypto_shash` hashing.
- Risks: parsing is boundary-check-heavy and returns `-ELIBBAD` on malformed images; digest correctness depends on exact canonicalization and exclusion rules; only supported digest algorithms provided by `mscode_parser.c` can pass.
- Study notes: Authenticode validation is split cleanly into “signature container trust” and “image bytes match digest in signed content.”
