# Research: sources/bpf-next/lib/asn1_encoder.c

Source group: `group-003956-8f5e4fa4ebed`
Grouped report: `Docs/researches/groups/group-003956-8f5e4fa4ebed_research.md`

## `sources/bpf-next/lib/asn1_encoder.c`
- Purpose: small set of ASN.1 encoding primitives for positive integers, OIDs, lengths, context-specific tags, octet strings, sequences, and booleans.
- Important symbols: `asn1_encode_integer()`, `asn1_encode_oid()`, `asn1_encode_tag()`, `asn1_encode_octet_string()`, `asn1_encode_sequence()`, `asn1_encode_boolean()`, plus internal `asn1_encode_length()` and `asn1_encode_oid_digit()`.
- API pattern: functions take `[data, end_data)` bounds and return the next write pointer or `ERR_PTR(-EINVAL)`. `asn1_encode_tag()` and `asn1_encode_sequence()` support a two-pass “encode in place / recode when length known” pattern using `NULL` payloads and negative or later-known lengths.
- Dependencies: uses tag-construction helpers/macros from `linux/asn1_encoder.h`; this is a generic encoder library, enabled by `CONFIG_ASN1_ENCODER`.
- Risks/study notes: functionality is intentionally limited. Integer encoding only supports non-negative values; explicit/context tags only handle short-form tags `<= 30`; `asn1_encode_length()` only supports up to 24-bit lengths and warns beyond that. The code is careful about bounds but callers must manage staged encoding correctly for the in-place recode flow.
