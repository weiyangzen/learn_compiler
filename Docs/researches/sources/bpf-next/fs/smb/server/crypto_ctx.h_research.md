# Research: sources/bpf-next/fs/smb/server/crypto_ctx.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/crypto_ctx.h`
- Purpose: public definition of pooled crypto context objects and lookup/release APIs.
- Important symbols: AEAD ID enum, `struct ksmbd_crypto_ctx`, `CRYPTO_GCM(c)`, `CRYPTO_CCM(c)`.
- Dependencies: Linux `crypto/aead.h`.
- Integration role: lets auth/encryption code request a reusable GCM or CCM transform holder without knowing pool internals.
- Risks: enum values start at 16, so `ccmaes` is sparsely indexed; this works because the array is sized to `CRYPTO_AEAD_MAX`, but it is easy to misread as a dense enum.
- Study notes: the header exposes only AEAD resources; signing/hash primitives are not pooled here.
