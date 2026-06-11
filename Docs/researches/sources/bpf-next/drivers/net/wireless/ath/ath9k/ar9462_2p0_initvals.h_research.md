# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9462_2p0_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9462_2p0_initvals.h`
- Purpose: AR9462 2.0 init-value header for a more complex device with dual-chain RX tables, PCIe PHY tuning, fast-clock settings, and alternate antenna/rx-gain configurations.
- Important symbols/configuration:
  - Aliases reuse external or prior-family data: `ar9462_2p0_mac_postamble -> ar9331_1p1_mac_postamble`, `common_wo_xlna_rx_gain -> ar9300...`, Japan TXFIR from `ar9300_2p2`.
  - Defines `ar9462_2p0_modes_fast_clock[][3]` for 5 GHz fast-clock operation only.
  - Core blocks include `*_mac_core`, `*_baseband_core`, `*_radio_core`, `*_soc_preamble`, `*_soc_postamble`, `*_baseband_postamble`, `*_radio_postamble`.
  - RX support is richer than earlier files: `common_rx_gain`, `common_mixed_rx_gain`, `baseband_postamble_5g_xlna`, `baseband_core_mix_rxgain`, `baseband_postamble_mix_rxgain`.
  - TX gain profiles include `low_ob_db`, `mix_ob_db`, and `high_ob_db`.
  - PCIe PHY power-management programming is visible in `ar9462_2p0_pciephy_clkreq_disable_L1`.
  - `radio_postamble_sys2ant` suggests a distinct system/antenna routing configuration.
- Dependencies: depends on external AR9300/AR9331 tables via macro aliases; otherwise internally self-contained.
- Integration role: provides a multi-configuration init matrix for AR9462 2.0 across band/bandwidth, RX topology, gain policy, antenna setup, and PCIe power state handling.
- Risks:
  - Many independently selectable knobs increase combinatorial validation burden.
  - Mixed-RX and 5G-XLNA overrides only touch a few registers, so misapplication may look superficially correct while producing RF regressions.
  - The file includes multiple duplicated ladders for `0x0000a***` and `0x0000b***` spaces; mirror consistency matters.
- Study notes: start with the common table taxonomy, then inspect how the small override tables modify it. The clearest pivots are `0x00009fd0`, `0x00009e3c`, `0x000160ac/16140/16540`, and the `0x0000a2dc`-`0x0000a63c` TX ladders.
