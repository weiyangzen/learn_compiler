# Research: sources/bpf-next/drivers/gpu/drm/vkms/vkms_configfs.c

Source group: `group-001823-8adec86b0c35`
Grouped report: `Docs/researches/groups/group-001823-8adec86b0c35_research.md`

## `sources/bpf-next/drivers/gpu/drm/vkms/vkms_configfs.c`
- Purpose: configfs frontend for creating, editing, linking, enabling, and destroying VKMS device configurations at runtime.
- Important symbols: per-object wrappers (`vkms_configfs_device`, `_plane`, `_crtc`, `_encoder`, `_connector`); `device_enabled_store()` creates/destroys a real VKMS device from a validated config; link handlers map configfs symlinks onto attach/detach APIs.
- Dependencies: configfs, mutexes with `scoped_guard`, the config subsystem, and driver entry points `vkms_create()`/`vkms_destroy()` plus connector hotplug trigger.
- Integration role: turns the abstract config graph into a userspace-manipulable tree under `/config/vkms`, with default child groups for planes/CRTCs/encoders/connectors and nested “possible_*” groups for relationship links.
- Risks: almost all mutation is blocked once `enabled` is true, but connector status changes are allowed live and trigger hotplug; object release paths depend on configfs lifetime callbacks and the device lock for consistency.
- Study notes: this file is mostly impedance-matching between configfs object model and `vkms_config.c` APIs. The special-case rejection of `DEFAULT_DEVICE_NAME` avoids clashing with the module-created default device.
