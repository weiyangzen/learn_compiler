# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/phy.h`
- Purpose: local PHY/RF metadata header defining RF-mode flags, RF register encoding helpers, masks, and small table record types.
- Important symbols: RF band/width flags, `MT_RF(bank, reg)` encoding, PLL-related masks, and table structs `mt76x0_bbp_switch_item`, `mt76x0_rf_switch_item`, `mt76x0_freq_item`, `mt76x0_rate_pwr_*`.
- Dependencies: shared register-pair types and kernel bit macros.
- Integration role: supplies the type system and symbolic constants required by `phy.c` and the large initialization headers.
- Risks: semantics are mostly implicit; misuse of `bw_band` bitmasks would silently select wrong rows from the static tables.
- Study notes: this header is the legend for decoding the RF table headers and selection logic.
