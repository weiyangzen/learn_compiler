# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.h

Source group: `group-002744-340014469737`
Grouped report: `Docs/researches/groups/group-002744-340014469737_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_tx.h`
- Purpose: TX-side HAL declarations for descriptor programming, status extraction, PHY/FES metadata layouts, and bank configuration bits.
- Important symbols: `struct hal_tx_info`, `struct hal_tx_status`, `struct hal_tx_phy_desc`, `struct hal_tx_fes_*`, `HAL_TX_BANK_CONFIG_*`, and prototypes for TX/REO command helpers.
- Dependencies: includes `../mac.h` and `hal_desc.h`; types depend on ath12k/mac80211 enums such as bandwidth and encryption types.
- Integration role: provides the data contract between ath12k DP/mac layers and the HAL implementation in `hal_tx.c` plus other unseen TX/REO code.
- Risks: several comments indicate TODO/status-of-spec concerns, especially around using actual descriptor macros and performance. `struct hal_tx_info` mixes many raw flag fields with encoded enums, so call sites must match descriptor semantics exactly.
- Study notes: `bank_id`, `dscp_tid_tbl_idx`, mesh/search fields, and `flags0/flags1` are the high-signal fields for understanding how ath12k selects TCL bank behavior.
