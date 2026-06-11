# Research: sources/bpf-next/drivers/gpu/drm/tegra/hda.h

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/hda.h`
- Purpose: lightweight shared format struct and parser declaration for HDA-derived HDMI audio configuration.
- Important symbols: `struct tegra_hda_format`, `tegra_hda_parse_format()`.
- Dependencies/integration: included by HDMI code to store current audio state.
- Risks/study notes: fields are purely decoded state; no transport/config logic lives here.
