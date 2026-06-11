# Research: sources/bpf-next/sound/soc/amd/vangogh/acp5x-i2s.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-i2s.c`
- Purpose: ACP5x CPU DAI driver for SP and HS I2S/TDM links, with added master-clock generation support.
- Important symbols/config: `acp5x_i2s_set_fmt()` toggles TDM and `master_mode`; `acp5x_i2s_hwparams()` computes sample resolution and, in master mode, `bclk_div`/`lrclk_div`; `acp5x_i2s_trigger()` optionally calls `acp5x_set_i2s_clk()`.
- Dependencies/integration: uses shared `acp5x.h` types/helpers; machine driver sets `play_i2s_instance`/`cap_i2s_instance` so codec-specific front ends land on SP vs HS interface.
- Risks/study notes: master-clock divisor tables only cover `S16_LE` and `S32_LE`; other advertised playback formats (`S8`, `U8`) may fail in master mode. The clock-provider mode switch does not reject unsupported values.
