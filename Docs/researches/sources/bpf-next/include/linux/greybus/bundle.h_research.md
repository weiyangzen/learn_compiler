# Research: sources/bpf-next/include/linux/greybus/bundle.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/bundle.h`
- Purpose: Greybus bundle object definition plus creation/runtime-PM helpers.
- Important symbols/config: `struct gb_bundle` embeds `struct device`, parent `gb_interface`, bundle/class/version IDs, CPort descriptor array, connection list, state array, and interface linkage; private constructors/destructors `gb_bundle_create/add/destroy`.
- Dependencies/integration: sits between interface and connection layers; runtime PM wrappers call standard PM APIs and are no-ops without `CONFIG_PM`.
- Risks: `cport_desc` and `state` ownership/lifecycle are not visible here; PM wrapper `gb_pm_runtime_get_sync()` handles negative return specially and must be paired correctly.
- Study notes: `BUNDLE_ID_NONE` uses `U8_MAX`, indicating IDs are 8-bit manifest-level identifiers.
