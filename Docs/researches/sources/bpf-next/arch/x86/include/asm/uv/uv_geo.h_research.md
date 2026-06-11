# Research: sources/bpf-next/arch/x86/include/asm/uv/uv_geo.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/uv/uv_geo.h`
Purpose: UV hardware geolocation/type layout definitions.

Important symbols/configuration: defines fixed-size `union geoid_u` and per-type substructures (`geo_node_s`, `geo_cpu_s`, `geo_mem_s`, etc.), plus constants like `GEO_TYPE_*` and `GEO_MAX_LEN`. Inline helpers `geo_rack()`, `geo_slot()`, and `geo_blade()` extract human-meaningful placement values.

Dependencies/integration: standalone data-layout header used by UV topology/location code.

Risks/study notes: `GEOID_SIZE` and union padding make this layout external-format sensitive. `geo_blade()` derives blade as `blade * 2 + slot`, a convention worth preserving when correlating with other UV numbering schemes.
