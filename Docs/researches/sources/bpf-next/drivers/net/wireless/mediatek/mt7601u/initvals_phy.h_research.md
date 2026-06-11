# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/initvals_phy.h

Source group: `group-002845-370e5928cbd5`
Grouped report: `Docs/researches/groups/group-002845-370e5928cbd5_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/initvals_phy.h`
- Purpose: static RF/BBP initialization and temperature/bandwidth mode tables for MT7601U PHY.
- Important symbols/integration: `RF_REG_PAIR`, `rf_central`, `rf_channel`, `rf_vga`, and the `bbp_mode_table` over normal/high/low temperature and 20/40 MHz variants. Risks/study notes: this is calibration-heavy hardware data; comments indicate some values intentionally override channel-specific behavior, especially around CCK channel 14.
