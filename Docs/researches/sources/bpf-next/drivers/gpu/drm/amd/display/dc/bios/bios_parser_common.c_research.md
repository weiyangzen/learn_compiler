# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.c

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.c`
- Purpose: shared BIOS-object-ID decoder that converts packed ATOM object IDs into internal `graphics_object_id` values.
- Important symbols: `object_id_from_bios_object_id`, plus internal helpers `object_type_from_bios_object_id`, `enum_id_from_bios_object_id`, `encoder_id_from_bios_object_id`, `connector_id_from_bios_object_id`, `generic_id_from_bios_object_id`.
- Dependencies: object-ID bit masks and constants from `grph_object_ctrl_defs.h` and `ObjectID.h`, and `dal_graphics_object_id_init`.
- Integration role: both parser generations depend on this translation when turning raw BIOS table entries into display-core object identifiers for connectors, encoders, routers, and generic objects.
- Risks: unknown IDs degrade to zeroed/unknown objects; unsupported encoder IDs call `ASSERT(0)`, so new firmware IDs can surface as debug-time failures if mappings lag hardware definitions.
- Study notes: this file is the canonical translation layer. Many higher-level lookups succeed or fail based on whether this mapping recognizes a BIOS object ID.
