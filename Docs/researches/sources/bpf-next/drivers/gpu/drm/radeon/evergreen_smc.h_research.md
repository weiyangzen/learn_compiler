# Research: sources/bpf-next/drivers/gpu/drm/radeon/evergreen_smc.h

Source group: `group-001778-3dc1fd22f48b`
Grouped report: `Docs/researches/groups/group-001778-3dc1fd22f48b_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/evergreen_smc.h`
- Purpose: packed firmware-facing data layout definitions for Evergreen SMC/memory-controller tables.
- Important symbols/configuration: `SMC_EVERGREEN_MC_REGISTER_ARRAY_SIZE` fixes the MC register table width at 16. `SMC_Evergreen_MCRegisterAddress`, `SMC_Evergreen_MCRegisterSet`, and `SMC_Evergreen_MCRegisters` describe the packed address/data table shape, including five data sets. Header offsets such as `EVERGREEN_SMC_FIRMWARE_HEADER_LOCATION`, `_softRegisters`, `_stateTable`, and `_mcRegisterTable` describe firmware header layout.
- Dependencies: includes `rv770_smc.h`, implying this header extends an earlier SMC schema family rather than standing alone.
- Integration role: provides binary layout definitions likely shared with firmware blobs or SMC-loading code; `#pragma pack(push, 1)` shows ABI layout is the priority.
- Risks: structure packing and fixed-width integer layout are critical; any compiler/layout drift would corrupt firmware communication. The header provides no validation helpers, so callers must interpret offsets and table bounds correctly.
- Study notes: treat this as binary schema, not ordinary C structs. The typedef duplication is legacy style but makes the ABI names explicit.
