# Research: sources/bpf-next/crypto/asymmetric_keys/x509_parser.h

Source group: `group-000969-c12752b6497d`
Grouped report: `Docs/researches/groups/group-000969-c12752b6497d_research.md`

## `sources/bpf-next/crypto/asymmetric_keys/x509_parser.h`
- Purpose: shared internal header for X.509 certificate objects and parser-related helper declarations.
- Important symbols: `struct x509_certificate` carries linked-list chain info, key/signature objects, IDs, raw DER field pointers, validity window, blacklist hash, and state flags (`seen`, `verified`, `self_signed`, `unsupported_sig`, `blacklisted`); declares `x509_cert_parse()`, `x509_decode_time()`, `x509_get_sig_params()`, and `x509_check_for_self_signed()`.
- Dependencies/integration: includes cleanup helpers, time types, SHA-256 size, and public-key/asymmetric-key interfaces.
- Risks: the struct contains many borrowed pointers into the original certificate blob; ownership and lifetime rules must be honored by callers.
- Study notes: reading this header first helps interpret the PKCS#7 chain-building and trust-validation code.
