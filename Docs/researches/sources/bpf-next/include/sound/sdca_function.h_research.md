# Research: sources/bpf-next/include/sound/sdca_function.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/sdca_function.h`
- Purpose: master SDCA data-model header for parsing and representing one SoundWire Device Class Audio function. It defines spec-derived enums for function types, entity types, controls, terminal/connector/channel semantics, plus core containers such as `sdca_control`, `sdca_entity`, `sdca_cluster`, `sdca_fdl_data`, and top-level `sdca_function_data`.
- Important symbols/config: hard caps such as `SDCA_MAX_ENTITY_COUNT`, `SDCA_MAX_CLUSTER_COUNT`, `SDCA_MAX_CHANNEL_COUNT`, `SDCA_MAX_DELAY_COUNT`, `SDCA_MAX_AFFECTED_COUNT`; control identity helpers `SDCA_CTL_TYPE()` and `SDCA_CTL_TYPE_S()`; inline range helpers `sdca_range()` and `sdca_range_search()`; exported lookup/parse APIs like `sdca_parse_function()`, `sdca_selector_find_control()`, and `sdca_id_find_cluster()`.
- Dependencies/integration/risk: depends on Linux types/HID and forward-declared device/ACPI/SoundWire-facing types; intended to be consumed by parser, regmap, interrupt, UMP, HID, and jack layers. Risks are mostly ABI/model drift: this header mirrors many SDCA spec tables, uses many numeric enums and string-name macros that must stay synchronized, and visibly references `SDCA_MAX_FUNCTION_COUNT` without defining it here, so consumers rely on external context.
