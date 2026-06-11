# Research: sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-aes.c`
Purpose: low-level MMIO/DMA backend for Keem Bay OCS AES/SM4, implementing raw block/AEAD operations and SG-to-hardware DMA linked-list creation.

Important symbols/configuration:
- Register offsets for AES core and DMA engine.
- DMA/AES control bits such as `AES_A_DMA_DMA_MODE_*`, `AES_ACTIVE_*`, `AES_COMPLETE_INT`.
- Linked-list descriptor: `struct ocs_dma_linked_list`.
- Public operations:
  - `ocs_aes_set_key()`
  - `ocs_aes_op()`
  - `ocs_aes_gcm_op()`
  - `ocs_aes_ccm_op()`
  - `ocs_create_linked_list_from_sg()`
  - `ocs_aes_irq_handler()`
- GCM helpers:
  - `ocs_aes_gcm_write_j0()`
  - `ocs_aes_gcm_read_tag()`
- CCM helpers:
  - `ocs_aes_ccm_write_b0()`
  - `ocs_aes_ccm_write_adata_len()`
  - `ocs_aes_ccm_do_adata()`
  - `ccm_compare_tag_to_yr()`

Dependencies:
- MMIO accessors, DMA APIs, SG DMA metadata.
- Constants from Crypto API headers (`AES_BLOCK_SIZE`, `GCM_AES_IV_SIZE`).
- Device context/type definitions in `"ocs-aes.h"`.

Integration role:
- Encapsulates the device-specific sequencing that higher layers call after they have mapped SGs and built OCS DLLs.
- Also provides a DMA-only bypass mode used by the core driver for copying.

Risks:
- This layer is timing-sensitive for CCM decrypt and busy-waits on performance counters / status bits.
- `ocs_create_linked_list_from_sg()` assumes the caller already DMA-mapped SG entries and uses `sg_dma_len/address` directly.
- `ocs_aes_validate_inputs()` is strict and returns `-EINVAL` on many shape mismatches; higher layers must normalize requests first.
- IRQ handling treats any DMA error bit as generic `-EIO` via `dma_err_mask`, losing detail.

Study notes:
- GCM uses register-based tag extraction; CCM decrypt feeds the encrypted tag back through the input FIFO and compares hardware-generated values.
- Endianness programming is centralized in `aes_a_set_endianness()` with a fixed literal `0x7FF`.
