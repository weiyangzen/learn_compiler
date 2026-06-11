# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.h

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_config.h`
- Purpose: type definitions, iteration macros, inline accessors, and public API for VKMS configuration objects.
- Important symbols: `struct vkms_config` plus per-node structs for plane/CRTC/encoder/connector; `vkms_config_*_for_each_*` macros; inline setters/getters for plane type, default pipeline, CRTC writeback, and connector status.
- Dependencies: Linux lists/xarray, DRM connector status enums, and `vkms_drv.h` types for temporary back-pointers.
- Integration role: this header is the contract used by driver init, configfs, tests, and connector/device creation paths.
- Risks: comments note several embedded pointers are “internal usage” only and not lifetime-managed by the config object.
- Study notes: the xarray-backed “possible” sets model graph edges, while list heads model object ownership/order.
