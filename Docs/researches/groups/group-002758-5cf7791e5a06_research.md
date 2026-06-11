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

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9330_1p2_initvals.h`
- Purpose: AR9331 1.2 revision delta header. It reuses most 1.1 content and overrides only tables that changed.
- Important symbols/configuration:
  - Most top-level aliases point straight back to 1.1: XTAL, SoC/mac pre/postamble, MAC core, RX gain without XLNA, and Japan TXFIR coefficients.
  - All three public TX-gain selectors (`high_power`, `low_ob_db`, `lowest_ob_db`) are forced to `ar9331_modes_high_ob_db_tx_gain_1p2`.
  - Revision-local tables are limited to `ar9331_modes_high_ob_db_tx_gain_1p2`, `ar9331_1p2_radio_core`, `ar9331_1p2_baseband_core`, `ar9331_1p2_baseband_postamble`, and `ar9331_common_rx_gain_1p2`.
- Dependencies: directly depends on `ar9330_1p1_initvals.h` symbols via macro aliasing, plus the same external `ar9300_*` TXFIR table.
- Integration role: acts as a patch layer over 1.1, minimizing duplication while still giving init code revision-specific entry points.
- Risks:
  - The macro flattening of all OB/DB variants to one table hides policy differences; callers may think they are selecting distinct gain behaviors when they are not.
  - Mixed inheritance/override structure makes review harder than a full standalone table set.
  - Small baseband/radio changes at specific addresses can be easy to miss when comparing revisions.
- Study notes: compare this file against 1.1 at `0x00016044`, `0x00016140`, `0x0000a398`-`0x0000a3ac`, `0x00009e04`, `0x0000a2d0`, and the RX gain ladder start at `0x0000a000`.

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9340_initvals.h`
- Purpose: AR9340 1.0 init-value set. This is a larger, more self-contained revision header with many distinct TX-gain profiles and dual-radio register regions.
- Important symbols/configuration:
  - Reuses some AR9300-era content by macro alias: `*_mac_postamble`, `*_soc_postamble`, `*_fast_clock`, RX gain tables, Japan TXFIR coefficients, DFS-channel postamble.
  - Defines local radio, baseband, MAC, and SoC tables, including `ar9340_1p0_radio_core`, `_radio_core_40M`, `_radio_postamble`, `_baseband_core`, `_baseband_postamble`, `_mac_core`, `_soc_preamble`.
  - TX gain is split into many policies: `lowest_ob_db`, `high_power`, `high_ob_db`, `low_ob_db`, `mixed_ob_db`, `low_ob_db_and_spur`, and `cus227`.
  - Several tables program both `0x000160**` and `0x000164**`/`0x000165**` ranges, indicating duplicated radio-chain blocks in the visible register map.
- Dependencies: depends on external AR9300 tables through macros; otherwise mostly standalone.
- Integration role: this is a primary revision-definition header rather than a thin delta. It exposes many selectable RF calibration/gain personalities for the same silicon revision.
- Risks:
  - The number of TX-gain variants raises selection complexity; wrong-table selection would silently alter output power/spur behavior.
  - Dual-chain register programming increases the chance of inconsistent chain updates.
  - Several tables differ only in a handful of rows, especially around `0x0000a2dc`-`0x0000a63c`; maintenance errors would be easy.
- Study notes: focus first on structure: common core tables, then compare the TX-gain families. The most informative addresses are the gain ladder blocks (`0x0000a500+`, `0x0000a600+`, mirrored `0x0000b2dc+`) and radio-chain-specific rows (`0x00016044/48`, `0x00016444/48`).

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

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9462_2p1_initvals.h`
- Purpose: AR9462 2.1 revision delta header. Like AR9331 1.2, it mostly aliases 2.0 content and overrides only a few tables.
- Important symbols/configuration:
  - Nearly all major blocks are macro-forwarded to 2.0: radio/baseband core, radio postambles, RX-gain tables, TX-gain tables, fast clock, PCIe PHY, and specialized mix/XLNA tables.
  - Local overrides are small and focused: `ar9462_2p1_mac_core`, `ar9462_2p1_baseband_postamble`, and `ar9462_2p1_soc_preamble`.
  - The notable explicit deltas visible here are `0x00008344` in `mac_core` and `0x000040a4` in `soc_preamble`.
- Dependencies: entirely dependent on `ar9462_2p0_initvals.h` symbol surface, plus whatever that file itself aliases.
- Integration role: supplies stable revision-specific symbol names while minimizing duplicated data for 2.1 silicon.
- Risks:
  - Alias-heavy structure makes it easy to miss that most 2.1 behavior is inherited, not locally defined.
  - Small overridden rows can have outsized hardware effects; reviewers need targeted diff discipline.
- Study notes: treat this file as a delta manifest. The main task is comparing its three local tables against the 2.0 equivalents and verifying which revision hooks stay inherited.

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
