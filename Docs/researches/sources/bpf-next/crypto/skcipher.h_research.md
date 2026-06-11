# Research: sources/bpf-next/crypto/skcipher.h

Source group: `group-000974-2dea4a2b47c4`
Grouped report: `Docs/researches/groups/group-000974-2dea4a2b47c4_research.md`

## `sources/bpf-next/crypto/skcipher.h`
- Purpose: local internal header that exposes skcipher support routines used across this crypto subtree.
- Important symbols/config: declarations for `crypto_lskcipher_encrypt_sg()`, `crypto_lskcipher_decrypt_sg()`, `crypto_init_lskcipher_ops_sg()`, and shared validator `skcipher_prepare_alg_common()`.
- Dependencies/integration: includes `<crypto/internal/skcipher.h>` plus local `"internal.h"`; it bridges generic skcipher frontend code with local lskcipher scatter-gather helpers.
- Risks/study notes: minimal logic here, but it marks an implementation boundary: files including this header can depend on local SG-backed lskcipher plumbing that is not part of the public crypto API.
