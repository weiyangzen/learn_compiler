# Research: sources/bpf-next/include/drm/drm_sysfs.h

Source group: `group-003719-23af9e01354c`
Grouped report: `Docs/researches/groups/group-003719-23af9e01354c_research.md`

## `sources/bpf-next/include/drm/drm_sysfs.h`
Purpose: sysfs/device-model hooks for DRM devices and connectors. Important symbols: class-device register/unregister plus hotplug/property event emitters for devices/connectors. Dependencies: DRM device, connector, property, and generic device core. Integration role: feeds uevents/sysfs-visible state changes out of the DRM core; risks are mainly sequencing around registration and hotplug/property notifications. Study notes: minimal API, but important when tracing userspace-visible hotplug behavior.
