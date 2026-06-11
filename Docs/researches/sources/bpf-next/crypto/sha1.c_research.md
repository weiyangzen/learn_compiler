# Research: sources/bpf-next/crypto/sha1.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/sha1.c`
Purpose: shash wrappers for library SHA-1 and HMAC-SHA1 with compatible export/import state encoding. Important symbols: `__crypto_sha1_{export,import}` plus core-only variants, exported `sha1_zero_message_hash`, and HMAC setup via `hmac_sha1_preparekey()`/`hmac_sha1_*` functions. Dependencies: `crypto/sha1.h` library implementation, layout assertions, and shash API. Integration role: exposes library SHA-1 through standard crypto names and state-serialization hooks. Risks/study notes: same layout-coupling risk as MD5; import restores HMAC outer state from the key object before loading hash state.
