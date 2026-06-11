# Research: sources/bpf-next/sound/soc/meson/aiu.h

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu.h`
- Purpose: Shared AIU data structures, register offsets, formats, and exported registration/probe helpers.
- Important symbols/configuration: `struct aiu`, `struct aiu_interface`, platform flags `has_acodec` and `has_clk_ctrl_more_i2s_div`, register offsets like `AIU_CLK_CTRL`, `AIU_MEM_I2S_START`, `AIU_HDMI_CLK_DATA_CTRL`, and `AIU_FORMATS`.
- Dependencies/integration: Included by all AIU subdrivers.
- Risks/study notes: `AIU_FORMATS` only advertises `S16_LE/S20_LE/S24_LE`, while some internal control components expose broader logical formats; that separation matters when tracing end-to-end constraints.
