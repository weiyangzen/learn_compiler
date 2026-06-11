# Research: sources/bpf-next/crypto/crypto_null.c

Source group: `group-000970-ab7d76703d5e`
Grouped report: `Docs/researches/groups/group-000970-ab7d76703d5e_research.md`

## `sources/bpf-next/crypto/crypto_null.c`
- Registers null algorithms for hashing, block cipher, and skcipher use cases: `digest_null`, `cipher_null`, and `ecb(cipher_null)`. All setkey/init/update/final paths are effectively no-ops, while cipher operations simply copy input to output.
- Integration is mostly for IPsec/testing/debug scenarios that need a formally registered “do nothing” primitive. Risks/study notes: these algorithms provide no security by design, the skcipher path only copies when buffers differ, and module init has a staged registration/unwind path because it publishes three separate algorithms.
