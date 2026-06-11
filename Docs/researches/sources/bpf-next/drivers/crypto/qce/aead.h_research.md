# Research: sources/bpf-next/drivers/crypto/qce/aead.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/aead.h`
- Purpose: AEAD-specific context and request structures plus template accessor for QCE.
- Important symbols: `qce_aead_ctx` stores encryption/auth keys, RFC4309 salt, authsize, fallback pointer, and `need_fallback`; `qce_aead_reqctx` stores DMA SG state, CCM temporary buffers/nonces, and trailing `fallback_req`.
- Dependencies/integration: includes `common.h` and `core.h`; used by `aead.c` and hardware programming in `common.c`.
- Risks/study notes: `fallback_req` at struct end is layout-sensitive for reqsize calculations; `QCE_MAX_KEY_SIZE` is 64 bytes, enough for auth keys and AES-256 but shared across different AEAD families.
