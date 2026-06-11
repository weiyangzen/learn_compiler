# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.h`
- Purpose: bridge-layer definitions and exported bridge helpers.
- Important symbols/configuration: `struct msm_dp_bridge` wraps `struct drm_bridge` with an `msm_dp` pointer; `to_dp_bridge()` is the common cast helper.
- Dependencies/integration: exposes bridge init, connector init, atomic hooks, mode-set/validation, and HPD helpers used across DP display and DRM glue.
- Risks: this header defines the public bridge ABI for this subdirectory; any bridge callback signature change propagates broadly.
- Study notes: useful as the map of which `dp_display.c` entry points are consumed by the DRM bridge layer.
