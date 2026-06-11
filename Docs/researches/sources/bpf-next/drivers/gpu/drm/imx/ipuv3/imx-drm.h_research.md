# Research: sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm.h

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm.h`
- Purpose: shared private DRM state and exported helper declarations for the IPUv3 i.MX stack.
- Important symbols/config: `struct imx_crtc_state` extends `drm_crtc_state` with `bus_format`, `bus_flags`, and DI pin selection; exports `imx_drm_encoder_parse_of()` and `ipu_planes_assign_pre()`.
- Dependencies: DRM core types and external `ipu_drm_driver`.
- Integration role: common contract between output encoders/bridges and the IPUv3 CRTC.
- Risks: output drivers must populate `imx_crtc_state` consistently or DI setup will be wrong.
- Study note: this header explains how bridge/encoder code communicates bus format and sync pin routing into the CRTC.
