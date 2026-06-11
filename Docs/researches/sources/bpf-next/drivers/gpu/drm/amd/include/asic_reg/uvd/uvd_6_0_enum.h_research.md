# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_enum.h

Source group: `group-001559-e3d633dca0ae`
Grouped report: `Docs/researches/groups/group-001559-e3d633dca0ae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_6_0_enum.h`
Purpose: symbolic enums for UVD 6.0-related field values and broader GPU tiling/format/debug encodings used when populating register bitfields.

Important symbols/configuration:
- Firmware messaging: `UVDFirmwareCommand`.
- Debug routing IDs: `DebugBlockId` and compressed `BY2/BY4/BY8/BY16` variants.
- Surface/tile/address config values: `ArrayMode`, `NumPipes`, `PipeInterleaveSize`, `BankInterleaveSize`, `NumShaderEngines`, `NumGPUs`, `RowSize`, `PipeConfig`, `NumBanks`, `MicroTileMode`, `TileSplit`.
- Pixel/buffer formats: `SurfaceFormat`, `ColorFormat`, `IMG_DATA_FORMAT`, `BUF_DATA_FORMAT`, numeric-format enums.
- Memory/cache/power policy enums: `MTYPE`, `TCC_CACHE_POLICIES`, `MEM_PWR_*`, `PERFMON_*`.

Dependencies:
- Designed to be used with mask/shift headers such as `uvd_6_0_sh_mask.h`.
- Standalone C enums; no code or validation helpers are included.

Integration role:
- Replaces magic numbers when programming packed register fields.
- Bridges register layouts to semantic domains: firmware commands, tiling, image formats, cache policy, debug mux selection.

Risks:
- This header mixes UVD-specific and wider ASIC/global enums; callers can misuse unrelated enums in the wrong field.
- Several enums contain `RESERVED`/`UNUSED` values; selecting them can program undefined hardware behavior.
- Enum names imply hardware contracts, but the header provides no compile-time field-to-enum binding.

Study notes:
- Most useful when decoding address-config fields from the mask headers.
- The debug-block enum tables are dense; treat them as lookup vocabularies rather than logic-bearing code.
