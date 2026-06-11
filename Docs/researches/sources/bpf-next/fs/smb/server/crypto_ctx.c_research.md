# Research: sources/bpf-next/fs/smb/server/crypto_ctx.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/crypto_ctx.c`
- Purpose: pooled allocation/reuse layer for expensive AEAD crypto transforms.
- Important symbols: internal `crypto_ctx_list`, `alloc_aead()`, `ksmbd_find_crypto_ctx()`, `ksmbd_release_crypto_ctx()`, `ksmbd_crypto_ctx_find_gcm()`, `ksmbd_crypto_ctx_find_ccm()`, create/destroy functions.
- Dependencies: Linux AEAD crypto API and CPU-count-based throttling.
- Integration role: supports `auth.c` encryption/decryption without allocating a fresh `crypto_aead` per request.
- Risks: the pool is intentionally capped relative to `num_online_cpus()`, and callers may block waiting for an idle context. `avail_ctx` counts both idle and checked-out contexts, so pool accounting must stay balanced on every failure path.
- Study notes: only GCM and CCM are supported; the `ccmaes` array name is historical/misleading because it stores both.
