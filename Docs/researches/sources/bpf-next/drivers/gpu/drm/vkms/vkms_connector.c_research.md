# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_connector.c`
- Purpose: DRM connector implementation for VKMS.
- Important symbols: `vkms_connector_detect()` reads status from the current config object when still present; `vkms_conn_get_modes()` synthesizes standard no-EDID modes and marks the default preferred mode; `vkms_trigger_connector_hotplug()` emits a helper hotplug event.
- Dependencies: DRM connector/atomic/probe helpers, config iteration, and `vkms_connector` wrapper type.
- Integration role: bridges `vkms_config_connector.status` into the live DRM connector state and provides hotplug behavior for configfs status changes.
- Risks: detection intentionally falls back to the connector’s current status if the backing config object was deleted, so runtime state can outlive config nodes.
- Study notes: mode enumeration is synthetic only in this visible code; there is no EDID generation path here.
