# Research: sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_main.c

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_main.c`
Purpose: main Intel IAA crypto driver implementing `acomp` deflate compression/decompression on top of Intel IDXD workqueues.

Important symbols/configuration:
- Global state: `iaa_devices`, per-CPU `wq_table`, enable/registration flags, sync-mode flags, topology counters, and `iaa_compression_modes`.
- Sysfs driver attributes:
  - `verify_compress`: toggle post-compress verification by decompressing and comparing CRC.
  - `sync_mode`: selects `sync`, `async`, or `async_irq`; notably `set_iaa_sync_mode("async")` currently sets `async_mode = false`, same as `sync`, which looks inconsistent with the comment.
- Workqueue/device management: `save_iaa_wq()`, `remove_iaa_wq()`, `rebalance_wq_table()`, `iaa_wq_get()/put()`, per-device compression-mode instantiation.
- Hardware submission paths:
  - `iaa_compress()` and `iaa_decompress()` build and submit `idxd_desc` IAX descriptors.
  - `iaa_desc_complete()` handles async completions and optional verify/decompress fallback.
  - `check_completion()` polls completion records and translates hardware status codes.
- Crypto API binding:
  - `iaa_comp_acompress()` / `iaa_comp_adecompress()` map SGs, choose a workqueue, submit hardware work, and unmap resources.
  - `iaa_acomp_fixed_deflate` registers as async `"deflate"` / `"deflate-iaa"`.

Dependencies:
- IDXD subdriver framework, IAX descriptor/completion structures, scatterlist DMA mapping, crypto `acomp`, NUMA/CPU topology helpers, and optional stats hooks.
- Fixed compression mode registered by `iaa_aecs_init_fixed()`.

Integration role:
- This is the full control-plane and data-plane driver: device probe/remove, per-CPU workqueue balancing, compression-mode lifecycle, hardware submission, completion handling, and crypto algorithm registration.

Risks:
- The `set_iaa_sync_mode()` `"async"` branch appears to disable async behavior instead of enabling submit-and-poll mode; that may be a bug or unfinished implementation.
- DMA mapping requires exactly one SG element for src and dst in the fast path; multi-SG requests are rejected.
- Compression verification remaps buffers with reversed DMA directions; failure handling must keep mappings balanced.
- Removal/refcount logic around `iaa_wq->remove` and async completions is concurrency-heavy.
- On repeated completion timeout, the driver globally disables IAA acceleration.
- Compression modes can only be added/removed while no devices exist; this is enforced but easy to miss when extending the subsystem.

Study notes:
- For data path, follow `iaa_comp_acompress()`/`iaa_comp_adecompress()` -> `iaa_compress()`/`iaa_decompress()` -> `check_completion()` or `iaa_desc_complete()`.
- For control path, follow module init -> fixed-mode registration -> IDXD subdriver probe -> `save_iaa_wq()` -> `rebalance_wq_table()` -> crypto registration.
- The provided code exposes only fixed-Huffman deflate mode; no dynamic Huffman mode is visible here.
