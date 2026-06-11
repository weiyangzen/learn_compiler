# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_id.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_id.h`
Purpose: compact 32-bit graphics object identifier encoding and typed extraction helpers.

Important symbols/configuration: object-type enums, per-type ID enums (controller, clock source, encoder, connector, engine, etc.), `struct graphics_object_id` bitfield layout, init/to-uint helpers, typed getters, equality helper, and `dc_connector_supports_analog`.

Dependencies/integration: foundational ID type for other display headers. Uses bitfields to mirror BIOS/object encodings while keeping the struct self-contained.

Risks: `dal_graphics_object_id_to_uint` depends on current bit layout assumptions; bitfield packing is compiler-sensitive in principle, though helper comments say layout must stay stable.

Study notes: this is a central ABI-ish identifier wrapper. Many higher layers pass `graphics_object_id` instead of raw enums.
