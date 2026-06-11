# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_smu14_driver_if.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_smu14_driver_if.h`
- Purpose: stripped-down SMU14 driver-interface ABI header with only the DAL-relevant definitions.
- Important symbols/configuration:
  - `SMU14_DRIVER_IF_VERSION 0x1`.
  - `PPCLK_e` ordering for clock IDs used in DALSMC messages.
  - `WatermarkRowGeneric_t`, `Watermarks_t`, `WatermarksExternal_t`.
  - `TABLE_WATERMARKS 2` and the rest of the table namespace.
- Dependencies: none in this file.
- Integration role: supplies the binary table layout and clock-ID enum used by the DCN401 SMU transport and watermark upload path.
- Risks:
  - It is explicitly “stripped-down”, so sync with the real firmware header is manual.
  - Table IDs differ from the DCN35/DCN42 local PMFW headers, so cross-generation reuse would be wrong.
- Study notes: this file is the DCN401-specific ABI anchor; the clock manager and SMU transport treat it as authoritative for table packing.
