# Research: sources/bpf-next/include/crypto/pkcs7.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/pkcs7.h`
Public PKCS#7 parser/verification API exposing parse/free, content extraction, trust validation, detached-data supply, verification, and digest extraction. It depends on key verification and public-key support. Risks are parser/verification pipeline coupling and detached-content workflows; this is interface-only, so follow the parser/trust/verify split in implementation files.
