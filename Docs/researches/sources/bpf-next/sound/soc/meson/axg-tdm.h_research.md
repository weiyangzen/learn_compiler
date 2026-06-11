# Research: sources/bpf-next/sound/soc/meson/axg-tdm.h

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/axg-tdm.h`
- Purpose: Shared TDM interface/stream state and helper declarations.
- Important symbols/configuration: `struct axg_tdm_iface`, `struct axg_tdm_stream`, `AXG_TDM_NUM_LANES`, `AXG_TDM_CHANNEL_MAX`, inline helpers `axg_tdm_lrclk_invert()` and `axg_tdm_sclk_invert()`.
- Dependencies/integration: Included across TDM interface and formatter drivers.
- Risks/study notes: `mask` pointers are owned externally and reused by stream logic; lifetime must match the DAI lifetime. Clock inversion helpers encode the driver’s interpretation of ALSA DAI format flags and are reused widely.
