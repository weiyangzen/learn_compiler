# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_req.h

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_req.h`
Purpose: NITROX request ABI/layout header for SE/AE instructions, crypto context images, SG component format, and helper builders for request buffers. Important symbols: `struct se_crypto_request`, `struct flexi_crypto_context`, packet header unions (`pkt_instr_hdr`, `pkt_hdr`, `slc_store_info`), `struct nitrox_softreq`, SG helpers, `flexi_aes_keylen()`, request buffer setup helpers. Dependencies: Linux DMA/scatterlist/crypto AES constants, `nitrox_dev.h`. Integration role: shared contract between algorithm frontends (`nitrox_skcipher.c`) and request manager (`nitrox_reqmgr.c`), plus hardware-facing bitfields/endian layout. Risks/study notes: bitfield unions are ABI-sensitive and rely on endianness guards; several helpers cast raw byte buffers to `scatterlist *`/`u64 *`, so alignment assumptions matter; `ctxl` comments say bytes while packet header later uses 64-bit words, so callers must normalize correctly.
