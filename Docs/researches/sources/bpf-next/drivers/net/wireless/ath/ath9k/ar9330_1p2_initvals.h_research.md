# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9330_1p2_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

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
