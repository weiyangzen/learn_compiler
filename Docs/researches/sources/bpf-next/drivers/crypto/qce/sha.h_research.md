# Research: sources/bpf-next/drivers/crypto/qce/sha.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/sha.h`
- Purpose: context and request-state declarations for QCE SHA/HMAC support.
- Important symbols: `qce_sha_ctx` stores padded HMAC auth key; `qce_sha_reqctx` stores partial buffer, digest, byte counts, original request pointers, state flags, temporary SG chain, auth key pointer, and result SG.
- Dependencies/integration: used by `sha.c`, `common.c`, and core dispatch.
- Risks/study notes: request context mixes persistent hash state and per-submission DMA metadata, so callers must reinitialize carefully; `to_ahash_tmpl()` reconstructs the template from crypto API internals rather than direct backpointer storage.
