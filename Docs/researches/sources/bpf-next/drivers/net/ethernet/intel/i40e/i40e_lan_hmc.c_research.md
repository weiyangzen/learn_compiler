# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.c

Source group: `group-002488-2f0142133a45`
Grouped report: `Docs/researches/groups/group-002488-2f0142133a45_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_lan_hmc.c`

This file builds LAN-specific HMC layout and context serialization. It computes FPM object placement, allocates/configures HMC storage, and packs Tx/Rx queue context structs into the hardware bit layout.

Important symbols and configuration:
- Layout sizing/alignment: `i40e_align_l2obj_base()`, `i40e_calculate_l2fpm_size()`. Object bases are aligned to `I40E_HMC_L2OBJ_BASE_ALIGNMENT` (512 bytes).
- HMC initialization/config: `i40e_init_lan_hmc()`, `i40e_configure_lan_hmc()`, `i40e_shutdown_lan_hmc()`.
- Object create/delete helpers: `i40e_create_lan_hmc_object()`, `i40e_delete_lan_hmc_object()`, plus local wrappers around SD/PD removal.
- Queue-context metadata tables: `i40e_hmc_txq_ce_info[]` and `i40e_hmc_rxq_ce_info[]`, each describing source struct offset, field width, and target bit position in HMC memory.
- Bit-pack writers: `i40e_write_byte/word/dword/qword()`, `i40e_set_hmc_context()`, `i40e_clear_hmc_context()`.
- Runtime context access: `i40e_hmc_get_object_va()`, `i40e_clear_lan_tx_queue_context()`, `i40e_set_lan_tx_queue_context()`, `i40e_clear_lan_rx_queue_context()`, `i40e_set_lan_rx_queue_context()`.

Dependencies and integration role:
- Uses the generic HMC allocator/model from `i40e_hmc.*`, hardware register reads/writes, and queue/FCoE size constants from `i40e_lan_hmc.h`.
- This is the bridge between abstract HMC storage management and concrete LAN resources such as Tx/Rx queue contexts programmed by the NIC.

Risks and study notes:
- The manual bit-packing code is endianness-aware but intricate; the comments explain why many source struct members are intentionally wider than the hardware field.
- `i40e_configure_lan_hmc()` can fall back from direct to paged HMC depending on `enum i40e_hmc_model`; studying failure handling in `i40e_create_lan_hmc_object()` is key.
- `i40e_hmc_get_object_va()` derives object addresses by recomputing FPM offsets and then translating through SD/PD tables; it is the critical lookup used before queue-context writes.
