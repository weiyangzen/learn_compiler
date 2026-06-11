# Research: sources/bpf-next/drivers/gpu/drm/drm_sysfs.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_sysfs.c`
- Purpose: DRM sysfs/class infrastructure for minors and connectors, including standard connector attributes and hotplug/property uevents.
- Important symbols/config: global `drm_class`, `drm_sysfs_init()/destroy()`, connector add/remove helpers, minor allocation `drm_sysfs_minor_alloc()`, sysfs attributes `status`, `enabled`, `dpms`, `modes`, `connector_id`, binary `edid`, and event emitters `drm_sysfs_hotplug_event()`, `drm_sysfs_connector_hotplug_event()`, `drm_sysfs_connector_property_event()`.
- Dependencies/integration/risks: integrates with the Linux device model, ACPI companion binding, component links to Type-C connectors, connector mode probing, and DRM minor registration. Study how connector sysfs writes to `status` manipulate `connector->force` and immediately call `fill_modes()`. Risk areas are user-triggered reprobe side effects, lifetime of `connector->kdev`, and keeping sysfs links/components in sync with connector/DDC/fwnode presence.
