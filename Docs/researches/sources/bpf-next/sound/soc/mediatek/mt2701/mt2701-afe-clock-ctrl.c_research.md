# Research: sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.c

Source group: `group-004364-e7a2eb27c9ba`
Grouped report: `Docs/researches/groups/group-004364-e7a2eb27c9ba_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt2701/mt2701-afe-clock-ctrl.c`
Implements MT2701 clock acquisition and runtime enable/disable sequences for the AFE, I2S paths, master clocks, and optional BT merge interface. Important symbols are `base_clks[]`, `mt2701_init_clock()`, `mt2701_afe_enable_clock()/disable_clock()`, `mt2701_afe_enable_i2s()/disable_i2s()`, and `mt2701_mclk_configuration()`, which select a PLL parent based on exact divisibility by `MT2701_PLL_DOMAIN_*_RATE`. Dependencies are the common private state in `struct mt2701_afe_private`, Linux clock API, and register programming via `regmap_*` on `ASYS_TOP_CON`, `AFE_DAC_CON0`, `PWR1_ASM_CON1`, and `PWR2_ASM_CON1`. Risks: `mt2701_enable_btmrg_clk()` assumes `mrgif_ck` is usable even though init may leave it `NULL`; `mt2701_mclk_configuration()` fails if the requested `mclk_rate` does not divide either PLL domain exactly.
