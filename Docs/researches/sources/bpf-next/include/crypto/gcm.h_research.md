# Research: sources/bpf-next/include/crypto/gcm.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/gcm.h`
Purpose: shared GCM/AES-GCM helpers, validation rules, and prepared context definition. Key symbols/config: IV sizes for plain/RFC4106/RFC4543 profiles, authsize and IPsec associated-data validators, `aesgcm_ctx`, `aesgcm_expandkey()`, and buffer-level encrypt/decrypt helpers. Dependencies/integration: combines `crypto/aes.h` prepared keys with `crypto/gf128hash.h` GHASH support. Risks/study notes: authsize validation differs between generic GCM and RFC4106, and IPsec helpers require associated-data lengths of exactly 16 or 20 bytes.
