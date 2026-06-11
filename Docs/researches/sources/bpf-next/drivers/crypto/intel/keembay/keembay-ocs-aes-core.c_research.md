# Research: sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-aes-core.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/keembay-ocs-aes-core.c`
Purpose: Crypto API front-end for Keem Bay OCS AES/SM4 acceleration, built on `crypto_engine` and the low-level `ocs-aes.*` helpers.

Important symbols/configuration:
- Transform context: `struct ocs_aes_tctx`
  - stores key, selected cipher, bound device, fallback tfm, `use_fallback`.
- Request context: `struct ocs_aes_rctx`
  - tracks mode/instruction, SG/DMA bookkeeping, DLL descriptors, CTS/CBC/GCM/CCM state.
- Key paths:
  - `check_key()`, `save_key()`
  - `kmb_ocs_sk_set_key()`, `kmb_ocs_aead_set_key()`
- Request admission:
  - `kmb_ocs_sk_common()`
  - `kmb_ocs_aead_common()`
- DMA prep and execution:
  - `kmb_ocs_sk_prepare_inplace()`, `_notinplace()`, `kmb_ocs_sk_run()`
  - `kmb_ocs_aead_dma_prepare()`, `kmb_ocs_aead_run()`
- Engine callbacks:
  - `kmb_ocs_aes_sk_do_one_request()`
  - `kmb_ocs_aes_aead_do_one_request()`
- Algorithm tables:
  - `algs[]` for skcipher
  - `algs_aead[]` for GCM/CCM AEAD

Dependencies:
- Crypto API (`skcipher`, `aead`, `crypto_engine`).
- Low-level MMIO/DMA helpers from `"ocs-aes.h"`: `ocs_aes_set_key()`, `ocs_aes_op()`, `ocs_aes_gcm_op()`, `ocs_aes_ccm_op()`, `ocs_create_linked_list_from_sg()`, `ocs_aes_bypass_op()`.
- SG utilities and DMA mapping APIs.
- Platform device / OF / IRQ setup.

Integration role:
- Registers Keem Bay driver names such as `cbc-aes-keembay-ocs`, `gcm-sm4-keembay-ocs`, optional ECB/CTS variants.
- Uses software fallback only for AES-192, because the hardware key validation path only accepts AES-128/AES-256 or SM4-128.
- Queues async work through one hardware device stored in a global list.

Risks:
- Fallback AEAD path reuses `aead_request_ctx(req)` as a subrequest buffer; correctness depends on the request-size calculation in `ocs_aes_aead_cra_init()`.
- `kmb_ocs_aead_dma_prepare()` uses `ocs_aes_bypass_op()` to copy AAD in not-in-place cases; this couples correctness to the AES bypass engine.
- Comment text around key sizes says “128-byte/256-byte” for AES and SM4, but the code clearly uses byte counts representing 128/192/256-bit keys.
- `kmb_ocs_aes_find_dev()` assumes at least one device is present when list lookup happens.

Study notes:
- The skcipher path normalizes CTS semantics: OCS uses CBC-CS2, but the driver swaps blocks to match Crypto API expectations of CBC-CS3-style behavior.
- GCM encrypt appends the tag in software after DMA cleanup; CCM encrypt relies on hardware layout behavior.
