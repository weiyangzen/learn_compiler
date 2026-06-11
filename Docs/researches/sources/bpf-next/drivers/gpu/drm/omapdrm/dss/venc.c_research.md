# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/venc.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/venc.c`
Analog TV encoder output driver supporting PAL/NTSC preset modes. It embeds large static register presets (`venc_config_*_trm`), programs VENC registers in `venc_write_config()`, manages PM/regulator/optional TV DAC clock, exposes a DRM bridge with fixed mode tables, and binds into DSS as a component. Depends on runtime PM, regulator/clock APIs, OF graph, DSS manager helpers, and DRM bridge helpers; integration role is the legacy composite/S-video output path on the digital channel. Risks/study note: behavior is heavily table-driven and mode-limited; any non-PAL/NTSC use is rejected, and analog polarity/channel semantics come from DT properties.
