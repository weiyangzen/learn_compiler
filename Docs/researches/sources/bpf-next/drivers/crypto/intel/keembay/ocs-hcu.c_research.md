# Research: sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.c

Source group: `group-001239-cb1d732f5ce4`
Grouped report: `Docs/researches/groups/group-001239-cb1d732f5ce4_research.md`

## `sources/bpf-next/drivers/crypto/intel/keembay/ocs-hcu.c`
Purpose: low-level HCU backend implementing MMIO configuration, DMA linked-list handling, hash state save/restore, digest computation, and hardware HMAC.

Important symbols/configuration:
- MMIO register offsets for HCU core and DMA block.
- Internal DMA list representation:
  - `struct ocs_hcu_dma_entry`
  - `struct ocs_hcu_dma_list`
- Core backend APIs:
  - `ocs_hcu_dma_list_alloc/free/add_tail()`
  - `ocs_hcu_hash_init/update/finup/final()`
  - `ocs_hcu_digest()`
  - `ocs_hcu_hmac()`
  - `ocs_hcu_irq_handler()`
- Hardware helpers:
  - `ocs_hcu_hw_cfg()`
  - `ocs_hcu_write_key()`, `ocs_hcu_clear_key()`
  - `ocs_hcu_ll_dma_start()`
  - `ocs_hcu_get/set_intermediate_data()`

Dependencies:
- HCU public types from `"ocs-hcu.h"`.
- DMA coherent allocation, DMA mapping, completions, polling utilities.
- SHA digest-size constants.

Integration role:
- Provides the device-primitive layer consumed by `keembay-ocs-hcu-core.c`.
- Supports both streaming hash continuation via intermediate chain/msg-length state and one-shot digest/HMAC.

Risks:
- `ocs_hcu_digest()` returns early on IRQ wait failure without unmapping the DMA buffer, so the failure path appears to leak a DMA mapping.
- DMA list entries store addresses in `u32`; the header enforces a 32-bit DMA mask, so callers must preserve that invariant.
- HMAC key programming writes reversed word order plus byte-swap config; correctness depends on the documented hardware endianness contract.

Study notes:
- Non-final hash updates use DMA completion IRQ, not HCU_DONE IRQ, because the engine does not signal completion until termination.
- Intermediate state includes both chaining value and bit-length counters, mirroring Merkle-Damgard continuation state.
