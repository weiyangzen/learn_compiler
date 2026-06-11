# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_aead.c

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_aead.c`
- Purpose: AEAD front-end for NITROX, currently implementing `gcm(aes)` and `rfc4106(gcm(aes))`.
- Important symbols/config: GCM parameter packing via `union gph_p3`, context setup (`nitrox_aes_gcm_setkey`, `nitrox_aead_setauthsize`), request building (`nitrox_set_creq`, `alloc_{src,dst}_sglist`), callbacks, init/exit, and the `aead_alg` registration table.
- Dependencies/integration/risk: depends on `nitrox_dev.h`, `nitrox_common.h`, and opaque request/context types from `nitrox_req.h`. Risks: direct writes to `aead->authsize`, mixed use of `*_ctx()` and `*_ctx_dma()` helpers, and `crypto_aead_set_reqsize()` appears to add `sizeof(struct aead_request)` into the request context size, which is unusual.
