# Research: sources/bpf-next/sound/soc/meson/aiu-encoder-i2s.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-encoder-i2s.c`
- Purpose: Playback-side AIU I2S encoder programming, covering descriptor layout, clock divider selection, DAI format, and startup clock enable.
- Important symbols: `aiu_encoder_i2s_setup_desc()` programs 2ch/8ch and 16/32-bit descriptor modes; `aiu_encoder_i2s_set_clocks()` derives bclk/lrclk from MCLK; `set_more_div` handles newer divider hardware.
- Dependencies/integration: Uses `struct aiu` clock topology from `aiu.h`; exported DAI ops are consumed by the CPU DAI definitions in `aiu.c`.
- Risks/study notes: Only 2 or 8 channels are allowed via a runtime constraint. There is an explicit hardware quirk where 16-bit 8-channel mode needs a 50% larger divider; that is a key place to re-check if clocking bugs appear on older/newer SoCs.
