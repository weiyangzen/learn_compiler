# Research: sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.h

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.h`
- Purpose: Register/bitfield header for Rockchip I2S/TDM controllers, extending plain I2S definitions with TDM slot/path/clock-div routing and SoC-specific GRF hiword-update macros.
- Important symbols: Adds `I2S_TXCR_PATH*`, `I2S_RXCR_PATH*`, `I2S_TDM_TXCR`, `I2S_TDM_RXCR`, `I2S_CLKDIV`, `TDM_*` helpers, and GRF configuration macros like `RK3308_I2S0_CLK_TXONLY`.
- Dependencies/integration: Directly consumed by `rockchip_i2s_tdm.c`; `HIWORD_UPDATE()` uses `FIELD_PREP_WM16_CONST` from `<linux/hw_bitfield.h>`.
- Study notes: IO-direction encodings differ from non-TDM I2S header because this controller’s GRF semantics are different; GRF macros are effectively ABI for DT-compatible SoCs.
