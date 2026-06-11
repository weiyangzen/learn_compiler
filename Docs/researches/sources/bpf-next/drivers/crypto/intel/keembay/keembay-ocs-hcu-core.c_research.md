# Research: sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-hcu-core.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-hcu-core.c`
Purpose: Crypto API `ahash`/HMAC front-end for the Keem Bay OCS Hash Control Unit, including streaming hash state handling and mixed HW/SW HMAC support.

Important symbols/configuration:
- Transform context: `struct ocs_hcu_ctx`
  - bound device, optional HMAC key, SM3/HMAC flags.
- Request context: `struct ocs_hcu_rctx`
  - algorithm metadata, buffer, DMA list, incremental hash context, SG progress tracking, HMAC mode flags.
- Request flags:
  - `REQ_FINAL`
  - `REQ_FLAGS_HMAC`
  - `REQ_FLAGS_HMAC_HW`
  - `REQ_FLAGS_HMAC_SW`
- Data-flow helpers:
  - `flush_sg_to_ocs_buffer()`
  - `kmb_ocs_dma_prepare()`
  - `kmb_ocs_hcu_dma_cleanup()`
- HMAC handling:
  - `prepare_ipad()`
  - `kmb_ocs_hcu_setkey()`
  - final OPAD software completion in `kmb_ocs_hcu_do_one_request()`
- Crypto API hooks:
  - `kmb_ocs_hcu_init/update/final/finup/digest/export/import`

Dependencies:
- Crypto engine and ahash internals.
- Low-level backend from `"ocs-hcu.h"`: DMA-list management, hash update/final/digest/HMAC operations.
- SHA2/SM3 constants and HMAC pad constants.
- DMA mapping and scatterwalk utilities.

Integration role:
- Registers async hashes and HMACs for SHA-224 (optional), SHA-256, SHA-384, SHA-512, and SM3.
- Chooses between pure hardware HMAC and software-assisted HMAC:
  - HW HMAC only when the request is final-only, non-empty, and key length fits the hardware limit.
  - Otherwise it hashes `k ^ ipad || m` incrementally and finishes with software-computed `k ^ opad || inner_digest`.

Risks:
- SW/HW HMAC mode switches are stateful per request; mixed update/final sequencing is subtle.
- `kmb_ocs_hcu_setkey()` hashes oversized HMAC keys by instantiating another ahash tfm by driver name; that creates a recursive dependency on the same driver registration set.
- Buffer sizing assumes `2 * SHA512_BLOCK_SIZE` is enough for the largest pad+partial/digest combination, which is true for visible algorithms.
- Error path in `kmb_ocs_hcu_do_one_request()` returns `rc` without calling `crypto_finalize_hash_request()`.

Study notes:
- Incremental requests keep partial trailing bytes in `rctx->buffer`; only block-aligned portions are sent to hardware until finalization.
- `export`/`import` simply memcpy the whole request context, including SG traversal state.
