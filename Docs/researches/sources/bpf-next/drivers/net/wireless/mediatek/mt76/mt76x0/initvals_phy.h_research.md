# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_phy.h

Source group: `group-002836-76d6c08fa83e`
Grouped report: `Docs/researches/groups/group-002836-76d6c08fa83e_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt76x0/initvals_phy.h`
- Purpose: large static RF/PLL/SDM configuration dataset for MT76x0 PHY bring-up and channel programming.
- Important symbols: central/channel-zero RF tables, bandwidth/band switch tables, frequency plans `mt76x0_frequency_plan` and `mt76x0_sdm_frequency_plan`, SDM channel list, external-PA overrides.
- Dependencies: `struct mt76_reg_pair`, `struct mt76x0_rf_switch_item`, `struct mt76x0_freq_item`, and RF-mode flags from `phy.h`.
- Integration role: provides the raw per-bank/per-channel constants used by `phy.c` to program RF state, PLL parameters, bandwidth transitions, and PA behavior.
- Risks: this is effectively firmware-like tuning data in C headers. Any mismatch between table selection logic and channel/band interpretation can break RF bring-up. The file is dense with magic numbers and duplicated-looking channel rows.
- Study notes: do not read linearly first. Start from the call sites in `phy.c` (`mt76x0_phy_set_chan_rf_params`, `mt76x0_phy_rf_init`) to understand which tables are used for which phase.
