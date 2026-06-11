# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.h

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.h`
- Purpose: connector wrapper definition and public helper declarations.
- Important symbols: `struct vkms_connector`, `drm_connector_to_vkms_connector`, `vkms_connector_init()`, and `vkms_trigger_connector_hotplug()`.
- Integration role: keeps VKMS-specific connector type separate from generic DRM connector APIs.
- Study notes: the wrapper is minimal; most behavior is implemented by DRM helper callbacks in `vkms_connector.c`.
