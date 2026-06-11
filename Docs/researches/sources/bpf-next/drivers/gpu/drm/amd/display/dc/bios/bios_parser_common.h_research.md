# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.h

Source group: `group-001379-28ac30415340`
Grouped report: `Docs/researches/groups/group-001379-28ac30415340_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/bios/bios_parser_common.h`
- Purpose: shared declaration surface for BIOS-object-ID conversion.
- Important symbols: `object_id_from_bios_object_id(uint32_t bios_object_id)`.
- Dependencies: includes `dm_services.h` and `ObjectID.h` so callers get the `graphics_object_id` type and related enums/macros.
- Integration role: common header imported by both parser implementations to keep raw-ID decoding centralized.
- Risks: minimal; correctness depends entirely on the `.c` mapping table staying aligned with firmware definitions.
- Study notes: small header, but it marks `object_id_from_bios_object_id` as a cross-parser primitive rather than an implementation detail.
