# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.c

Source group: `group-002809-527c3810df1b`
Grouped report: `Docs/researches/groups/group-002809-527c3810df1b_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-utils.c`
- Purpose: generic utility helpers for TSO/A-MSDU segmentation and mathematically correct averaging of negative dBm values.
- Important symbols: `iwl_tx_tso_segment()`, `iwl_average_neg_dbm()`, internal `iwl_div_by_db()`.
- Dependencies: networking stack GSO helpers, 802.11 header helpers, IP/TCP header access, skbuff list manipulation, and exported symbol plumbing.
- Integration role: shared helper code for TX datapath packet preparation and RF/noise/statistics processing.
- Risks/study notes: `iwl_tx_tso_segment()` mutates `skb_shinfo()` fields temporarily and reconstructs QoS/IP details per segment; `iwl_average_neg_dbm()` intentionally works in pseudo-linear fixed-point space, so it is more numerically careful than a naive average and should be preserved as-is unless revalidated.
