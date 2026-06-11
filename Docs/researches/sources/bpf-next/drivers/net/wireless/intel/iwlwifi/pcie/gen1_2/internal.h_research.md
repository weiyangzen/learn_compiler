# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/internal.h

Source group: `group-002821-83e4fb492f33`
Grouped report: `Docs/researches/groups/group-002821-83e4fb492f33_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/pcie/gen1_2/internal.h`

- Purpose: internal PCIe transport header for gen1/gen2 code. It defines RX/TX queue structures, allocator state, transport-private state, inline helpers for interrupts/queues/TSO/context boot, and prototypes for nearly all internal PCIe transport entry points.
- Important symbols/configuration: RX constants like `RX_NUM_QUEUES`, `RX_POST_REQ_ALLOC`, `FIRST_RX_QUEUE`; core structs `iwl_rx_mem_buffer`, `iwl_rxq`, `iwl_rb_allocator`, `iwl_pcie_txqs`, and `iwl_trans_pcie`; TX constants/macros such as `IWL_TRANS_PCIE_MAX_FRAGS`, `IWL_TSO_PAGE_DATA_SIZE`, `iwl_txq_get_tfd()`, `iwl_txq_crosses_4g_boundary()`; interrupt helpers `_iwl_{enable,disable}_interrupts()`, `iwl_enable_fw_load_int_ctx_info()`, and rfkill helpers.
- Dependencies: pulls in low-level CSR/FH/IO/transport/op-mode headers and exposes the common types used across `pcie/*.c`. Many helpers branch on `trans->mac_cfg->device_family`, `gen2`, MSI-X enablement, and debugfs config.
- Integration role: this is the internal ABI for the PCIe transport implementation. The `.c` files in this subset share state and helper semantics through this header rather than through public transport interfaces.
- Risks: the `iwl_trans_pcie` state object is large and spans IRQ, DMA, queueing, power, reset, and debug responsibilities, so locking and lifetime rules are central. Inline helpers encode device-family-specific behavior, which makes call sites concise but can hide important differences. Queue stop/wake helpers immediately call back into op_mode, so bitmap state and callback ordering matter.
- Study notes: use this header as the map before reading PCIe transport `.c` files. The struct comments are dense and describe ownership/lifetime boundaries better than the call sites do.
