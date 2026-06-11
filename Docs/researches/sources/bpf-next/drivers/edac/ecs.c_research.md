# Research: sources/bpf-next/drivers/edac/ecs.c

Source group: `group-001279-937be9dd1b3f`
Grouped report: `Docs/researches/groups/group-001279-937be9dd1b3f_research.md`

## `sources/bpf-next/drivers/edac/ecs.c`
- Purpose and integration: generic EDAC ECS feature-description builder, intended to expose a unified sysfs interface for on-die error check scrub controls such as DDR5 ECS; it is consumed by the higher-level EDAC device-feature registration path.
- Important symbols and dependencies: per-FRU context types, attribute ID enum, and macro-generated `show`/`store` methods for `log_entry_type`, `mode`, `reset`, and `threshold`; `ecs_attr_visible()` enables or downgrades attributes based on which callbacks exist in `struct edac_ecs_ops`; `edac_ecs_get_desc()` allocates one attribute group per media FRU. Depends on opaque EDAC feature types from other headers, especially `struct edac_dev_feat_ctx` and `struct edac_ecs_ops`.
- Risks and study notes: the store macros convert userspace text with `kstrtoul()` into `unsigned long` and pass it straight to backend ops, so validation is entirely backend-defined; `attr_groups` must already have enough space for `num_media_frus`, as this function only fills the caller-provided array.
