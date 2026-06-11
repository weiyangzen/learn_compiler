# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.c`
- Purpose: implementation of the runtime VKMS topology/configuration model and its validation/debugfs exposure.
- Important symbols: `vkms_config_create()`/`destroy()`, `vkms_config_default_create()`, `vkms_config_is_valid()`, and create/destroy/attach/detach helpers for planes, CRTCs, encoders, and connectors. Relationship sets are stored in `xarray`s.
- Dependencies: list APIs, xarray, DRM debugfs/printing, and `vkms_device` linkage via `config->dev`.
- Integration role: serves both static default-device creation (`vkms_drv.c`) and dynamic configfs-driven device assembly (`vkms_configfs.c`); validity checks gate whether a config can instantiate a VKMS device.
- Risks: `vkms_config_default_create()` collapses all failures into `ERR_PTR(-ENOMEM)` even when an attach helper failed for another reason; validation limits are strict (`1..31` objects of each kind).
- Study notes: validation is intentionally structural, not behavioral. The `*_destroy_*` helpers also scrub reverse links by detaching dependent relationships before freeing nodes.
