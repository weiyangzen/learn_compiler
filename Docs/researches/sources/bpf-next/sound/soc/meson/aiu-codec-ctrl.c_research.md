# Research: sources/bpf-next/sound/soc/meson/aiu-codec-ctrl.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-codec-ctrl.c`
- Purpose: HDMI codec-control component that selects AIU PCM vs I2S input feeding the HDMI codec path.
- Important symbols: `aiu_codec_ctrl_mux_put_enum()` resets then reapplies both clock and data source; DAPM widget `HDMI CTRL SRC`; three DAIs mirroring the ACODEC structure.
- Dependencies/integration: Also built on `meson-codec-glue`; registered from `aiu.c` for all AIU variants.
- Risks/study notes: The mux logic hard-resets source selection before setting the new source, implying source switching is treated as disruptive and not glitch-free.
