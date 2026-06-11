# Research: sources/bpf-next/drivers/crypto/ccree/cc_hash.h

Source group: `group-001232-d614cdb861de`
Grouped report: `Docs/researches/groups/group-001232-d614cdb861de_research.md`

## `sources/bpf-next/drivers/crypto/ccree/cc_hash.h`
- Purpose: shared hash-layer constants, request-context layout, and public hash/SRAM helper prototypes for the CryptoCell driver.
- Important symbols: `HMAC_IPAD_CONST` / `HMAC_OPAD_CONST`; size limits such as `CC_MAX_HASH_DIGEST_SIZE`, `CC_MAX_HASH_BLCK_SIZE`, and `HASH_MAX_LEN_SIZE`; XCBC key offsets `XCBC_MAC_K1_OFFSET..K3_OFFSET`; export/import guard `CC_EXPORT_MAGIC`.
- `struct ahash_req_ctx` is the main per-request scratch area. It stores double-buffered block staging, digest/opad/result buffers, DMA addresses, MLLI metadata, current SG pointer, and `xcbc_count` for MAC update bookkeeping.
- Inline helpers `cc_hash_buf_cnt()`, `cc_hash_buf()`, `cc_next_buf_cnt()`, and `cc_next_buf()` implement the double-buffer selection logic used by the buffer manager and hash paths.
- Dependencies: includes `cc_buffer_mgr.h` for DMA-buffer types and MLLI definitions; exposed APIs are implemented in `cc_hash.c`.
- Risks: request state is large because it embeds max-size digest and block buffers for all supported algorithms; any ABI/state-size mismatch with export/import users would be subtle because the exported format is raw internal state.
