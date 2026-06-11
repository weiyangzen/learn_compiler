# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9565_1p0_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9565_1p0_initvals.h`
- Purpose: init-value header for AR9565 1.0, covering a more integrated design with MAC/baseband/radio/SOC data, RX gain tables, several TX gain profiles, and PCIe PHY workarounds.
- Important symbols: `ar9565_1p0_mac_core`, `*_baseband_core`, `*_radio_core`, `*_soc_preamble/postamble`, `*_Common_rx_gain_table`, `*_common_wo_xlna_rx_gain_table`, `*_pciephy_clkreq_disable_L1`, `*_modes_fast_clock`, and three TX-gain families: `low_ob_db`, `high_ob_db`, and `high_power`. Aliases reuse `ar9331_1p1_mac_postamble` and `ar9300_2p2` TXFIR data.
- Dependencies: uses external shared postamble/TXFIR symbols and Linux integer typedefs; consumers must understand that symbol casing is inconsistent (`Common_rx_gain_table` vs `common_wo_xlna_rx_gain_table`).
- Integration role: provides all RF/BB bring-up data for AR9565 and includes a standalone PCIe PHY sequence for disabling CLKREQ/L1 behavior, which is platform-integration-sensitive rather than pure RF tuning.
- Risks: casing differences in exported symbol names increase lookup/maintenance risk; the TX gain tables are dense and mode-specific, so board/frontend mismatch is likely fatal; repeated raw constants make semantic review difficult.
- Study notes: compared with AR955x/AR9580, this file has fewer chains and more platform-oriented glue like PCIe PHY handling; the `high_ob_db` vs `high_power` tables are worth studying side-by-side because they differ in both TX ladder values and some radio settings.
