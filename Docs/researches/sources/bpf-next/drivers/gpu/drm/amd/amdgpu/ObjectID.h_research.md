# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ObjectID.h

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ObjectID.h`
Purpose: legacy/shared object-ID definitions for BIOS-facing graphics objects: GPU, encoder, connector, router, and generic objects.

Important symbols/configuration:
- Object categories: `GRAPH_OBJECT_TYPE_*`
- Raw IDs: `ENCODER_OBJECT_ID_*`, `CONNECTOR_OBJECT_ID_*`, `ROUTER_OBJECT_ID_*`, `GENERIC_OBJECT_ID_*`
- Bit layout:
  - `OBJECT_ID_MASK`, `ENUM_ID_MASK`, `OBJECT_TYPE_MASK`
  - shifts `OBJECT_ID_SHIFT`, `ENUM_ID_SHIFT`, `OBJECT_TYPE_SHIFT`
- Constructor macro: `CONSTRUCTOBJECTFAMILYID(type, id)`
- Large set of precomposed 16-bit IDs like `ENCODER_INTERNAL_UNIPHY_ENUM_ID1`, `CONNECTOR_DISPLAYPORT_ENUM_ID6`, etc.

Dependencies/integration:
- Pure header macro table; no code dependencies beyond optional `_X86_` packing pragmas.
- Comments repeatedly note “Shared with BIOS”, indicating ABI-like coupling with ATOM BIOS object tables.

Risks:
- Numeric aliases exist: `ENCODER_OBJECT_ID_ALMOND` and `ENCODER_OBJECT_ID_NUTMEG` both use `0x22`, which can be surprising if code assumes uniqueness.
- This is macro-heavy and untyped; misuse can compile cleanly.
- Reserved/deleted gaps suggest historical compatibility constraints rather than clean enum design.

Study notes:
- Useful for decoding ATOM BIOS object tables and connector/encoder routing.
- The file encodes a stable binary/object namespace more than runtime logic; changes here are ABI-sensitive.
