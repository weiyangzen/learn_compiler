# Research: sources/bpf-next/include/crypto/md5.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/md5.h`
Public MD5/HMAC-MD5 constants and incremental/one-shot interfaces. Key data structures are `md5_ctx`, `hmac_md5_key`, and `hmac_md5_ctx`; the file also exposes zero-message hash and prepared-key APIs. Risks are mostly security-policy oriented: MD5 is legacy, but this header still matters for compatibility, so study zeroization guarantees and prepared-key reuse patterns.
