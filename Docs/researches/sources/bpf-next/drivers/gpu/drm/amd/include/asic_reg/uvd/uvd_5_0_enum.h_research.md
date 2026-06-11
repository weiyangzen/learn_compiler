# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_enum.h

Source group: `group-001558-74148c78400e`
Grouped report: `Docs/researches/groups/group-001558-74148c78400e_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/uvd/uvd_5_0_enum.h`
- Purpose: large enum catalog for UVD 5.0-era firmware commands, address/tiling encodings, debug block IDs, formats, cache policies, and memory/power control values.
- Important symbols/configuration: `UVDFirmwareCommand` defines the VCPU/firmware command stream vocabulary; many `*Config`/tiling enums map directly onto address-config register fields; `DebugBlockId` and its packed variants provide symbolic block selectors; format enums (`SurfaceFormat`, `IMG_DATA_FORMAT`, `BUF_NUM_FORMAT`, etc.) encode rendering/storage formats; power-control enums define memory sleep/shutdown policy values.
- Dependencies/integration: this header complements register programming headers by turning opaque field values into named constants; it is especially relevant for code that builds command buffers, interprets debug-routing selectors, or fills address-format fields.
- Risks: enum names span multiple subsystems beyond pure UVD, so consumers must know the exact register/protocol context before reusing values; several enums contain reserved slots, older aliases, and packed “BY2/BY4/BY8/BY16” debug variants that are easy to misuse.
- Study notes: the header is most useful when grouped mentally into domains rather than read linearly: firmware commands, memory/address tiling, debug routing, pixel/buffer formats, and power-management controls.
