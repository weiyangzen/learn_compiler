# Research: sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dsi/dsi_cfg.c`
- Purpose: SoC/version configuration database for MSM DSI host blocks.
- Important symbols/configuration: per-platform `msm_dsi_config` tables define regulator bulk supplies, bus clock names, register shift, and controller base-address variants; `msm_dsi_host_cfg_ops` tables choose version-specific clock, DMA-buffer, and rate-calculation behavior; `dsi_cfg_handlers[]` maps `(major, minor)` hardware versions to config+ops.
- Dependencies/integration: consumed by `dsi_host.c` after runtime version detection to parameterize probe and controller behavior.
- Risks: base-address lists and version mappings are hardware-selection logic; a missing or wrong entry will misidentify controllers or choose incompatible ops. The lookup walks backward, so later entries override earlier ones for exact matches.
- Study notes: this is the data-driven half of DSI host bring-up; compare with `dsi_get_version()` and `dsi_host_get_id()` in `dsi_host.c`.
