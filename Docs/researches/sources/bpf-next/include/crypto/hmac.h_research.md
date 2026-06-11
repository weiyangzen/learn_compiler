# Research: sources/bpf-next/include/crypto/hmac.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/hmac.h`
Purpose: shared HMAC pad-byte constants. Key symbols/config: `HMAC_IPAD_VALUE` and `HMAC_OPAD_VALUE`. Dependencies/integration: used by HMAC implementations and helpers to build inner/outer padded keys. Risks/study notes: minimal constant header; no API surface beyond the two byte values.
