# Research: sources/bpf-next/drivers/crypto/qce/cipher.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/cipher.h`
- Purpose: shared skcipher context/request definitions for QCE block cipher implementations.
- Important symbols: `qce_cipher_ctx` with raw encryption key and fallback skcipher; `qce_cipher_reqctx` with flags, IV, SG tables, cryptlen, and trailing `fallback_req`.
- Dependencies/integration: used by `skcipher.c`, `common.c`, and core dispatch through `to_cipher_tmpl()`.
- Risks/study notes: comments document expected request layout; only encryption key material is stored, so hardware programming logic must derive mode-specific handling elsewhere.
