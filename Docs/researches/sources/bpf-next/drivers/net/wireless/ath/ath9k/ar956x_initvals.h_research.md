# Research: sources/bpf-next/drivers/net/wireless/ath/ath9k/ar956x_initvals.h

Source group: `group-002759-e4b0fe8b4196`
Grouped report: `Docs/researches/groups/group-002759-e4b0fe8b4196_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath9k/ar956x_initvals.h`
- Purpose: QCA956x 1.0 init-value header with a mix of inherited AR955x/AR9300/AR9462 definitions and many native baseband/radio/RX/TX tables.
- Important symbols: aliases wire in shared pieces like `qca956x_1p0_mac_core`, `mac_postamble`, `soc_*`, `common_wo_xlna_rx_gain_*`, `modes_fast_clock`; native tables include `*_baseband_core`, `*_baseband_postamble`, `*_radio_core/postamble`, Japan 2484 TXFIR coefficients, multiple TX gain ladders (`xpa`, `no_xpa`, `low_ob_db`, `green`), `common_rx_gain_table`, and `xlna_only`.
- Dependencies: depends heavily on other initval families and on consumer code understanding column layouts such as `[3]` meaning a register plus two mode columns (`5G`, `2G`) rather than the more common 4-mode shape.
- Integration role: supports a 3-chain design and exposes more frontend variants than simpler headers, including dedicated tables for low-OB, green TX power, and XLNA-only receive tuning.
- Risks: the `green` table intentionally repeats writes to `0x0000a7f4`; that looks odd in source review but may encode a required sequenced ramp, so “deduplicating” would be dangerous; mixed alias/native composition makes provenance harder to track; several tables tweak overlapping registers (`a410`, `a414`-`a430`, radio chain registers), increasing selection complexity.
- Study notes: this header is one of the richest for studying ath9k board-specific RF tuning. Compare `modes_no_xpa_tx_gain_table`, `modes_no_xpa_low_ob_db_tx_gain_table`, and `modes_no_xpa_green_tx_gain_table` to understand how power-saving and frontend constraints are expressed purely as alternate register ladders.
