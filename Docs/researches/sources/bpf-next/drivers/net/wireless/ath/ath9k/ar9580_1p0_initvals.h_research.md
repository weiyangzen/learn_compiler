# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9580_1p0_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9580_1p0_initvals.h`
- Purpose: AR9580 1.0 init-value header for a high-end 3-chain part, with full radio/baseband/MAC tables and multiple TX gain strategies.
- Important symbols: native `ar9580_1p0_radio_core/postamble`, `baseband_core/postamble`, `baseband_postamble_dfs_channel`, `mac_core`, `rx_gain_table`, and several TX gain tables (`low_ob_db`, `high_power`, `lowest_ob_db`, `mixed_ob_db`, `type6`). Shared aliases pull in SOC data, MAC postamble, some TX gain families, fast clock, and RX/TXFIR tables from `ar9300_2p2`.
- Dependencies: relies on shared `ar9300_2p2` symbols and on init code choosing the right TX gain table for board calibration policy. Tables use both four-mode `[5]` and two-mode `[3]` layouts.
- Integration role: likely serves as the complete init set for AR9580-based cards, including DFS-specific baseband overrides and multiple calibrated TX ladder options.
- Risks: many TX-gain tables are near-duplicates with subtle differences in ladder steps and radio-chain settings, so wrong table selection could degrade output power, EVM, or regulatory compliance; DFS postamble overrides are small but safety-critical for radar channels.
- Study notes: this file shows the fullest expression of ath9k’s “data-driven hardware init” model. The TX tables are the main variation axis; `high_power`, `mixed_ob_db`, and `lowest_ob_db` can be compared to infer which registers represent PA bias/output-backoff tuning versus digital ladder selection.
