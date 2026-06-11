# Research: sources/bpf-next/drivers/crypto/hisilicon/sec/sec_algs.c

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_algs.c`
- Purpose: Linux crypto API frontend for the legacy SEC engine, currently implementing async `skcipher` algorithms (AES/DES/3DES in ECB/CBC/CTR/XTS).
- Important symbols/configuration: `sec_c_alg_cfgs[]` maps software enum values to BD bitfields; `sec_alg_tfm_ctx` carries DMA key material and a request template; `sec_request` and `sec_request_el` split large requests into <=`SEC_REQ_LIMIT` chunks; `sec_algs[]` registers the crypto algorithms with priority `4001`.
- Main flow: setkey allocates coherent DMA for keys and prebuilds a template; encrypt/decrypt path `sec_alg_skcipher_crypto()` maps/scatters buffers, splits large requests, builds hardware SGL chains, allocates BDs, queues them via `sec_queue_send()`, and completes via `sec_skcipher_alg_callback()`.
- Dependencies/integration: depends on `sec_drv.h` queue and descriptor types, DMA pools for HW SGLs, Linux crypto skcipher API, and queue callbacks from `sec_drv.c`.
- Risks: complex memory ownership across split SG lists, DMA mappings, and async completion; chaining modes update IVs in callback context; backlog admission condition is subtle and queue-space logic is easy to regress; comments note DES ECB is untested. `sec_send_request()` treats `-EAGAIN` as unexpected/dead path.
- Study notes: the critical concepts are BD templating, per-request splitting, and how software queues preserve chaining order when hardware queues are out-of-order.
