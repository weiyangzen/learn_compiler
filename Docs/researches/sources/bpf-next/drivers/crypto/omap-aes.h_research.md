# Research: sources/bpf-next/drivers/crypto/omap-aes.h

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/omap-aes.h`
- Purpose: shared register map, flags, context structs, and cross-file function declarations for the OMAP AES/GCM driver family.
- Important symbols: register offset macros like `AES_REG_KEY/IV/CTRL/DATA_N/TAG_N`, control bits for CBC/CTR/GCM and counter width, request mode flags `FLAGS_*`, and queue/cache sizing constants.
- Core structs: `omap_aes_ctx` stores key/nonce/fallback skcipher; `omap_aes_gcm_ctx` adds expanded AES key; `omap_aes_reqctx` carries per-request IV/auth tag/fallback request; `omap_aes_pdata` abstracts SoC-specific offsets and trigger callback; `omap_aes_dev` is the runtime device state with engine, DMA, SG bookkeeping, and AEAD/skcipher request pointers.
- Dependencies/integration: depends on Linux crypto engine, skcipher/aead APIs, DMA, scatterlists, completions, and platform data supplied by implementation files.
- Risks/study notes: many semantics are encoded in bitfields and flag shifts, so cleanup/copy state must match `FLAGS_*_ST_SHIFT`; `fallback_req` is intentionally last in `omap_aes_reqctx`, implying reqsize/layout assumptions elsewhere.
