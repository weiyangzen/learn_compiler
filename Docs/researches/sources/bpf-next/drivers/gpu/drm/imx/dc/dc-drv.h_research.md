# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-drv.h

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-drv.h`
- Purpose: central internal header for the i.MX8 DC driver object graph.
- Important symbols: `struct dc_drm_device`, `struct dc_subdev_info`, `to_dc_drm_device()`, `dc_subdev_get_id()`, extern platform-driver declarations, KMS/CRTC/plane init prototypes.
- Dependencies: DRM device/encoder headers plus internal DE/KMS/PE headers.
- Integration role: defines the master state container that all component bind callbacks populate.
- Risks: arrays are indexed by fixed display/unit counts and physical-instance IDs; a bad `dc_subdev_get_id()` mapping breaks pipeline wiring.
- Study notes: `dc_subdev_get_id()` keys entirely on MMIO start address rather than DT aliases or instance numbers.
