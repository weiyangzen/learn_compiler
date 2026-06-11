# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/ini.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ini.h`
- Purpose: defines packed INI/NVS calibration/configuration file layouts for wl1271/wl128x family devices.
- Important content: general platform parameters, 2.4/5 GHz static radio params, FEM-specific dynamic radio params, smart-reflex arrays, per-rate/per-channel power limits, insertion-loss data, and full `wl1271_nvs_file` / `wl128x_nvs_file` container layouts.
- ABI/schema role: this is binary tooling–relevant format definition. Field sizes, ordering, padding bytes, FEM module mapping macros, and fixed section sizes such as `WL1271_INI_NVS_SECTION_SIZE` and `WL1271_INI_LEGACY_NVS_FILE_SIZE` matter for parsing and generation.
- Dependencies: not referenced by the visible `.c` files here, but clearly intended for firmware calibration/NVS loading code elsewhere in wlcore/wl12xx.
- Risks: tightly packed vendor calibration schema with model-specific divergence; confusingly similar wl1271 vs wl128x structs and FEM entry remapping (`WL12XX_FEM_TO_NVS_ENTRY`) make tooling easy to get wrong.
- Study notes: treat this as an external binary contract. Any serializer/deserializer must honor `__packed`, explicit padding bytes, and the “NVS section must be first” rule.
