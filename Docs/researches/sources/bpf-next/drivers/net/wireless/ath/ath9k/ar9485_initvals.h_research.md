# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9485_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9485_initvals.h`
- Purpose: AR9485 1.1 init-value header. This file combines revision core tables with several 2.4 GHz-oriented TX-gain policies, green/power-save variants, and PCIe PHY low-power settings.
- Important symbols/configuration:
  - Aliases include `ar9485_modes_lowest_ob_db_tx_gain_1_1 -> ar9485Modes_low_ob_db_tx_gain_1_1`, `ar9485_1_1_mac_postamble -> ar9331_1p1_mac_postamble`, and Japan TXFIR reuse from `ar9300_2p2`.
  - RX is split into `ar9485_common_rx_gain_1_1` and `ar9485Common_wo_xlna_rx_gain_1_1`.
  - TX profiles are numerous: `high_power`, `green_ob_db`, `high_ob_db`, `low_ob_db`, and `green_spur_ob_db`.
  - `ar9485_1_1` is a small standalone table containing only `0x0000a580`-`0x0000a5bc`, likely meant as a reusable fragment for one TX-gain region.
  - Core init data is in `*_radio_core`, `*_baseband_core`, `*_soc_preamble`, `*_baseband_postamble`, `*_radio_postamble`, `*_mac_core`.
  - PCIe low-power tuning appears in `*_pcie_phy_clkreq_disable_L1` and `*_pll_on_cdr_on_clkreq_disable_L1`.
- Dependencies: depends on `u32` plus external reused tables/macros from AR9331 and AR9300 families.
- Integration role: provides a full AR9485 revision-specific register set plus multiple power/output-spur tradeoff tables and platform power-management register scripts.
- Risks:
  - TX-gain families are similar but not identical; choosing the wrong “green” or “spur” variant could alter both power and spectral behavior.
  - Some arrays have large runs of zeros or constant values, which makes accidental truncation/copy errors hard to spot.
  - The standalone `ar9485_1_1` fragment overlaps address ranges present in gain tables; integration code must avoid conflicting writes.
- Study notes: study the differences among the `*_tx_gain_1_1` families first; that is where most policy meaning lives. Secondary points of interest are the RX-gain contrast at `0x00009e*` and the PCIe low-power register triplets at `0x00018c00`-`0x00018c08`.
