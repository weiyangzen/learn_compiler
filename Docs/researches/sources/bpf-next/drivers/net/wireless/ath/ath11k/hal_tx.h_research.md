# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_tx.h

Source group: `group-002733-c62f790a6ee1`
Grouped report: `Docs/researches/groups/group-002733-c62f790a6ee1_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/hal_tx.h`
- **Purpose:** Public TX HAL interface and the compact software description of a transmit TCL command.
- **Important symbols/config:** `struct hal_tx_info` is the main input contract for TX descriptor construction: DMA address, descriptor type, encapsulation, encryption, checksum/flag words, AST lookup fields, TID/LMAC, DSCP table index, RBM, and mesh enable. `struct hal_tx_status` is the software-parsed completion summary. Small config macros define address-search modes and TX status flag bits.
- **Dependencies/integration:** Includes `hal_desc.h` and `core.h`; its APIs are implemented in `hal_tx.c` and partly in `hal_rx.c` (`ath11k_hal_reo_cmd_send`). Used by datapath code to populate TCL rings and interpret WBM release completions.
- **Risks/study notes:** `meta_data_flags` feeds `HAL_TCL_DATA_CMD_INFO0_CMD_NUM`, so naming is slightly misleading if read casually. `ring_id` exists in `hal_tx_info` but is not used by the visible setup function, which suggests either future use or usage elsewhere. The fastest way to understand this header is to align each field with the `HAL_TCL_DATA_CMD_INFO*` masks in `hal_desc.h`.
