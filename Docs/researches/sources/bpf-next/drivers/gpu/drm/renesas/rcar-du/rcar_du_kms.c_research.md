# Research: sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.c

Source group: `group-001799-528ca70de204`
Grouped report: `Docs/researches/groups/group-001799-528ca70de204_research.md`

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.c`
- Purpose: DU modeset/bootstrap layer: pixel-format table, framebuffer validation/creation, DMA GEM import policy, global atomic check/commit tail, encoder/VSP/CMM discovery, group/CRTC creation, and DRM mode_config setup.
- Important symbols/configuration: `rcar_du_format_infos[]` maps DRM formats to V4L2/fixed-function plane register settings; `rcar_du_fb_create()` validates pitch/alignment/chroma pitch rules; `rcar_du_modeset_init()` wires up groups, VSPs, CMMs, CRTCs, encoders, writeback, and default routing.
- Dependencies/integration: central orchestration point across `drv`, `group`, `crtc`, `plane`, `encoder`, `vsp`, and `cmm` modules; also hooks DRM mode_config and atomic helpers.
- Risks: format support differs materially by generation; VSP-backed vs direct-memory-backed paths change both DMA constraints and atomic-check behavior; DT parsing for VSP/CMM/encoder topology is strict and a common probe failure source.
- Study notes: for Renesas, this is the best high-level entry point after `rcar_du_drv.c`. The format table is also the ABI surface for userspace framebuffer formats.
