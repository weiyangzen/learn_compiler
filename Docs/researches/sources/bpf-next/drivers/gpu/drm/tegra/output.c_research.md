# Research: sources/bpf-next/drivers/gpu/drm/tegra/output.c

Source group: `group-001810-e5088fdec427`
Grouped report: `Docs/researches/groups/group-001810-e5088fdec427_research.md`

## `sources/bpf-next/drivers/gpu/drm/tegra/output.c`
- Purpose: common output helper layer for Tegra connectors/bridges/panels: mode enumeration, HPD detection/IRQ handling, EDID/CEC hookup, DT parsing, and output lifecycle.
- Important symbols: `tegra_output_connector_get_modes()`, `tegra_output_connector_detect()`, `tegra_output_probe()/remove()`, `tegra_output_init()/exit()`, `tegra_output_find_possible_crtcs()`, suspend/resume helpers.
- Dependencies/integration: integrates DRM panel/bridge/EDID helpers, I2C DDC, GPIO HPD, DT properties (`nvidia,panel`, `nvidia,ddc-i2c-bus`, `nvidia,edid`, `nvidia,hpd`), and CEC notifier support.
- Risks/study notes: panel-provided modes take precedence over EDID. HPD IRQ is intentionally disabled until connector init to avoid races. `tegra_output_find_possible_crtcs()` falls back to `0x3` if DT linkage is missing, which is pragmatic but broad.
