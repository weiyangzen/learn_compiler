# Research: sources/bpf-next/drivers/crypto/bcm/spu.c

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/spu.c`
- Purpose: SPU-M message construction/parsing utilities for Broadcom crypto offload. `spum_dump_msg_hdr()` decodes big-endian MH/SCTX/BDESC/BD for debug; `spum_create_request()`, `spum_cipher_req_init()`, and `spum_cipher_req_finish()` build request headers for AEAD/hash/skcipher flows.
- Important symbols/dependencies: uses generic enums/param structs from [spu.h], SPU-M wire layout from [spum.h], and logging/helpers from [util.h]. Size/padding helpers include `spum_*_ctx_max_payload()`, `spum_hash_pad_len()`, `spum_gcm_ccm_pad_len()`, `spum_assoc_resp_len()`, `spum_digest_size()`, `spum_wordalign_padlen()`, and `spum_ccm_update_iv()`.
- Risks/study notes: header parsers trust layout and only sanity-check at end, so malformed buffers can overrun during debug parsing; SCTX sizing assumes key/IV lengths are word-aligned (`len / 4`); behavior is deliberately workaround-heavy for hardware quirks (`HASH_TYPE_FULL/FIN` avoided, XTS tweak forced into payload, AEAD IV length hardwired to 0).
