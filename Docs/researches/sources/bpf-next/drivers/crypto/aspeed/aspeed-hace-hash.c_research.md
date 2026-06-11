# Research: sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-hash.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/aspeed/aspeed-hace-hash.c`
- Purpose: async hash driver for HACE SHA1/SHA224/SHA256 on all supported chips plus SHA384/SHA512 on AST2600, with export/import state support and fallback when a hardware step cannot proceed.
- Important symbols/configuration: fixed IV tables for each SHA family; `aspeed_sham_reqctx` tracks digest buffer, counters, flags, SG walk position, and padding scratch; `SHA_FLAGS_FINUP` distinguishes final-padding handling; AST2600 selects SG-list DMA preparation via `aspeed_ahash_dma_prepare_sg()`.
- Dependencies: `aspeed-hace.h` hash command bits, `crypto_engine`, `ahash` internals, scatterwalk, DMA API, SHA constants from `<crypto/sha*.h>`.
- Integration role: provides HACE hash algorithms to the shared HACE core, chunking large requests through repeated hardware launches while preserving intermediate digest state in `rctx->digest`.
- Risks: fallback path depends on correct `export/import` round-tripping of internal state and only covers the remaining unprocessed tail; DMA prep maps digest and optional padding buffers per chunk, so failure handling/unmap symmetry is important; AST2600 SG mode caps SG descriptors by the fixed source buffer size, so oversized SG lists are partially processed and rolled into repeated updates.
- Study notes: the interesting design point is incremental hashing without hardware context save registers: after each hardware run, the digest buffer becomes the next run’s initial state, and final padding is synthesized in software by `aspeed_ahash_fill_padding()`.
