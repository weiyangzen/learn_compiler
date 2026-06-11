# Research: sources/bpf-next/crypto/md5.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/md5.c`
Purpose: shash wrappers for library MD5 and HMAC-MD5, including import/export compatibility state formats. Important symbols: `__crypto_md5_{export,import}` normalize `bytecount` plus trailing partial-byte count, `md5_zero_message_hash` is exported, and parallel HMAC paths reuse library helpers like `hmac_md5_preparekey()`. Dependencies: `crypto/md5.h` library context/layout, shash API, and static layout assertions. Integration role: makes library MD5 available through the generic crypto API with both plain and HMAC names. Risks/study notes: correctness depends on the layout assertions staying true across library context changes.
