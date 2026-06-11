# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.h

Source group: `group-002732-67f8b37f42f5`
Grouped report: `Docs/researches/groups/group-002732-67f8b37f42f5_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/dp_tx.h`
- Purpose: public TX datapath header exposing transmit, completion, REO command, HTT control, and monitor setup APIs.
- Important symbols/configuration: `struct ath11k_dp_htt_wbm_tx_status` is the compact FW completion payload used by the HTT completion path; exported functions split into packet TX, REO command submission, HTT requests, and RX monitor/ring filter configuration.
- Integration role: `dp_rx.c` relies on `ath11k_dp_tx_send_reo_cmd()` for RX reorder queue and cache management; setup code elsewhere uses HTT configuration prototypes from here.
- Dependencies: includes `core.h` and `hal_tx.h`; callers need core datapath structs and HAL enum definitions.
- Risks: interface changes affect both TX and RX datapath because REO command submission is shared across them.
- Study notes: this header is small but useful for locating TX/control entry points quickly.
