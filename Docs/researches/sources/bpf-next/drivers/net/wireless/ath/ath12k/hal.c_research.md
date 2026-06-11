# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/hal.c

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/hal.c`
- Purpose: generic HAL/SRNG implementation layer. It wraps chip-specific `hal_ops`, manages shared ring pointer memory, sets up SRNG objects, and provides common ring traversal/update helpers.
- Important symbols:
  - SRNG setup/init: `ath12k_hal_srng_init()`, `_deinit()`, `_setup()`, `_get_entrysize()`, `_get_max_entries()`, `_get_params()`;
  - ring traversal: `ath12k_hal_srng_src_get_next_entry()`, `_src_peek()`, `_dst_get_next_entry()`, `_dst_peek()`, free-count helpers;
  - synchronization: `ath12k_hal_srng_access_begin()` / `_end()`, shadow config/update helpers;
  - HAL wrappers: RX/TX descriptor setters/getters, REO cache clear, ring-id resolution, WBM link-desc setup, TLV encode/decode helpers.
- Dependencies: `debug.h`, `hif.h`, DMA coherent allocation, chip-specific `hal_ops` supplied elsewhere.
- Integration role: abstraction layer between ath12k datapath/control code and device-family-specific register/descriptor formats.
- Risks:
  - ring pointer correctness depends on matching `ring_dir`, `mac_type`, and shared-memory vs MMIO update paths;
  - source-ring free-space logic reserves one slot; callers must not assume full `num_entries` usability;
  - several comments note performance-sensitive `% ring_size` operations and mixed power-of-two/non-power-of-two ring sizes.
- Study notes: understand `hal_ops` first, then read SRNG helpers. Much of the file is generic delegation plus common pointer bookkeeping.
