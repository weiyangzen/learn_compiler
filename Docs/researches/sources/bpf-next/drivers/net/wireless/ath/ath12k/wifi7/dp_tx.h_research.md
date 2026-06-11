# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.h`
- Purpose: declaration header for Wi-Fi 7 TX datapath APIs.
- Important symbols/config: exports `ath12k_wifi7_dp_tx()`, `ath12k_wifi7_dp_tx_completion_handler()`, and `ath12k_wifi7_dp_tx_get_vdev_bank_config()`.
- Dependencies: ath12k datapath/core types from surrounding includes.
- Integration role: lets generic/core Wi-Fi 7 code call into the architecture-specific TX send/completion/configuration routines.
- Risks: none in the header.
- Study notes: the surface is intentionally narrow compared with RX; most TX specialization is internal to `dp_tx.c`.
