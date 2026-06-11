# Research: sources/bpf-next/drivers/staging/media/Kconfig

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/media/Kconfig`
- Purpose: top-level staging media menu with current and deprecated subtrees.
- Key symbols/config: `STAGING_MEDIA` main gate, `STAGING_MEDIA_DEPRECATED` nested gate, and conditional `source` entries for atomisp/av7110/imx/ipu3/ipu7/max96712/meson/sunxi/tegra and deprecated atmel.
- Dependencies/integration: enabled only when `MEDIA_SUPPORT` is also on.
- Risks/study notes: text explicitly warns these drivers do not meet normal kernel/media API quality.
