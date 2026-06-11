# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar9340_initvals.h

Source group: `group-002758-5cf7791e5a06`
Grouped report: `Docs/researches/groups/group-002758-5cf7791e5a06_research.md`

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
