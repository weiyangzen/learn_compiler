# Research: sources/bpf-next/drivers/gpu/drm/radeon/ObjectID.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ObjectID.h`
- BIOS/shared header defining object-type, encoder, connector, router, and generic object IDs plus composed enum-ID macros used by AtomBIOS-style tables.
- Important symbols: `GRAPH_OBJECT_TYPE_*`, `ENCODER_OBJECT_ID_*`, `CONNECTOR_OBJECT_ID_*`, `CONSTRUCTOBJECTFAMILYID`, and many packed `*_ENUM_ID*` macros.
- Dependencies: plain preprocessor and fixed-width IDs; optional `#pragma pack(1)` on `_X86_`.
- Integration role: semantic dictionary for parsing or matching BIOS object tables, especially display topology and encoder/connector routing.
- Risks/study notes: this is effectively ABI data shared with BIOS blobs; some IDs alias each other (`ALMOND`/`NUTMEG` both `0x22`), so callers must interpret values in context.
