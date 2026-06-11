# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_tx.c

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_tx.c`
- **Purpose:** TX-side HAL implementation for TCL data command setup, DSCP-to-TID hardware table programming, and initialization of TCL data ring TLV headers.
- **Important symbols/config:** `dscp_tid_map[]` is the built-in default 64-entry DSCP→TID policy. `ath11k_hal_tx_cmd_desc_setup()` writes `struct hal_tcl_data_cmd` from `struct hal_tx_info`. `ath11k_hal_tx_set_dscp_tid_map()` enters register-programming mode, packs eight 3-bit mappings into 24-byte hardware table payloads, and writes them through HIF. `ath11k_hal_tx_init_data_ring()` pre-seeds each ring entry with `HAL_TCL_DATA_CMD` TLV headers.
- **Dependencies/integration:** Uses descriptor masks from `hal_desc.h`, generic ring helpers from `hal.h`, HIF MMIO accessors from `hif.h`, and a hardware-specific mesh hook via `ab->hw_params.hw_ops->tx_mesh_enable`.
- **Integration role:** This file is the software-to-TCL serializer for transmit buffer descriptors and the code that programs the per-table QoS mapping state used by hardware classification.
- **Risks/study notes:** Descriptor setup assumes callers already prepared `hal_tx_info` consistently; there is little validation. DSCP map programming is register-order sensitive and temporarily toggles a programming-enable bit, so partial failures could leave TCL in an unexpected state. Study `hal_tcl_data_cmd` in `hal_desc.h` alongside `hal_tx_info` in `hal_tx.h`; the field mapping is almost one-to-one.
