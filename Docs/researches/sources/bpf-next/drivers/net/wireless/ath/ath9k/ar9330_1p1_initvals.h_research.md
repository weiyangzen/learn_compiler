# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9330_1p1_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9330_1p1_initvals.h`
- Purpose: AR9331/AR9330 1.1 revision init-value catalog. The file is almost entirely register programming tables keyed by operating mode, plus a few alias macros that reuse older data.
- Important symbols/configuration:
  - Alias macros reuse external tables: `ar9331_1p1_baseband_core_txfir_coeff_japan_2484 -> ar9300_2p2_*`, `ar9331_modes_high_power_tx_gain_1p1 -> ar9331_modes_lowest_ob_db_tx_gain_1p1`.
  - Core tables are split by block: `*_mac_core`, `*_baseband_core`, `*_radio_core`, `*_soc_preamble`, `*_soc_postamble`.
  - Mode-specific postambles and gain tables use 5-column rows with explicit mode comments: `5G_HT20`, `5G_HT40`, `2G_HT40`, `2G_HT20`.
  - There are multiple TX-gain personalities: `lowest_ob_db`, `low_ob_db`, `high_ob_db`; RX has both `common_rx_gain` and `common_wo_xlna_rx_gain`.
  - XTAL variants are separated into `ar9331_1p1_xtal_25M` and `ar9331_1p1_xtal_40M`.
- Dependencies: relies on `u32` and on externally defined tables/macros named `ar9300_*`. Internal reuse is also heavy through naming conventions rather than generated composition.
- Integration role: provides the immutable per-revision register scripts that higher-level ath9k init code can select by chip revision, RF band, bandwidth, crystal frequency, and desired gain profile.
- Risks:
  - Register values are opaque magic constants; accidental edits are hard to validate by inspection.
  - Several tables differ only slightly; copy/paste drift is a real maintenance hazard.
  - Alias `high_power_tx_gain_1p1` to `lowest_ob_db_tx_gain_1p1` is non-obvious and easy to misread during bring-up/debugging.
- Study notes: this file is a good baseline for later AR9331 revisions. Track deltas around `0x0000a5xx` TX-gain ladders, `0x00009e*` baseband postamble values, and the XTAL-specific rows.
