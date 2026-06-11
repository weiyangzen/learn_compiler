# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_pptable.h

Source group: `group-001589-50cdaaf19ff7`
Grouped report: `Docs/researches/groups/group-001589-50cdaaf19ff7_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_pptable.h`
- Purpose: packed BIOS/firmware PowerPlay table schema for Vega10. This is the binary contract used when parsing VBIOS PPTable contents.
- Important symbols/configuration: `#pragma pack(push, 1)` forces exact on-wire layout. `ATOM_Vega10_POWERPLAYTABLE` is the top-level table with offsets to all subtables. Numerous revisioned subtable structs exist for fan control and power tune (`_Fan_Table`, `_Fan_Table_V2`, `_Fan_Table_V3`, `_PowerTune_Table`, `_V2`, `_V3`), plus flexible-array dependency tables for clocks, voltages, PCIe, states, and hard limits.
- Dependencies/integration: consumed directly by `vega10_processpptables.c` through offset arithmetic and `le16_to_cpu` / `le32_to_cpu` decoding. Macros such as `ATOM_VEGA10_PP_PLATFORM_CAP_*` and classification flags feed platform-cap setup and power-state classification.
- Risks: every offset and revision field is ABI-critical. Flexible array members and packed structs make mis-sized reads easy if offsets or revisions are wrong. The file assumes little-endian encoded firmware data and requires all consumers to convert fields explicitly.
- Study notes: this header is the schema source of truth for Vega10 PPTable parsing. The multiple revisioned fan/powertune structs explain the revision checks in the parser.
