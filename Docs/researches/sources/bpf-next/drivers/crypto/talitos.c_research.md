# Research: sources/bpf-next/drivers/crypto/talitos.c

Source group: `group-001251-197cd6edef8b`
Grouped report: `Docs/researches/groups/group-001251-197cd6edef8b_research.md`

## `sources/bpf-next/drivers/crypto/talitos.c`
- Purpose: full Freescale/NXP SEC “talitos” platform driver. It owns device/channel reset, IRQ/tasklet completion, DMA descriptor submission, RNG registration, and Linux crypto API registration for AEAD, skcipher, and ahash/HMAC.
- Important symbols:
  - Descriptor/DMA helpers: `to_talitos_ptr*()`, `map_single_talitos_ptr*()`, `talitos_sg_map*()`, `talitos_edesc_alloc()`.
  - Queueing/completion: `talitos_submit()`, `flush_channel()`, `get_request_hdr()`, `current_desc_hdr()`.
  - HW lifecycle: `reset_channel()`, `reset_device()`, `init_device()`, `talitos_probe()`, `talitos_remove()`.
  - Error/IRQ paths: `talitos_error()`, `DEF_TALITOS{1,2}_INTERRUPT`, `DEF_TALITOS{1,2}_DONE`.
  - Crypto entrypoints: `aead_*`, `skcipher_*`, `ahash_*`, plus `driver_algs[]` descriptor-template table.
- Dependencies and configuration: heavily tied to Linux DMA, scatterlist, tasklets/workqueues, platform/of APIs, hwrng, and the crypto subsystem. Behavior splits on SEC generation via `has_ftr_sec1()` and feature bits derived from DT compatibles/properties.
- Integration role: this is the main “glue” layer between kernel crypto requests and talitos descriptor hardware. `driver_algs[]` encodes which Linux algorithm names map to which descriptor type / execution units; `hw_supports()` filters those registrations against DT-advertised capabilities.
- Risks visible here:
  - DMA mapping calls generally do not check mapping failure paths.
  - A large amount of SEC1/SEC2 bifurcation exists in hot paths; descriptor layout/link-table mistakes would be hard to validate.
  - Error recovery is complex: some cases continue channels, others reset channel/device and purge queues. That makes correctness sensitive to subtle ISR/status interpretation.
  - Async hash state is intricate on SEC1, especially split-request handling and the zero-length-message workaround in `talitos_handle_buggy_hash()`.
- Study notes: read in layers: `talitos_probe()`/feature setup first, then request submission/completion, then one family at a time (`ipsec_esp`, `common_nonsnoop`, `common_nonsnoop_hash`). `driver_algs[]` is the best index for supported modes and descriptor header composition.
