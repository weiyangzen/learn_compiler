# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.h`
- Purpose: local PMFW driver-interface header for DCN3.5/DCN3.51, including DMA table layouts and SMU wrapper prototypes.
- Important symbols/configuration:
  - `PMFW_DRIVER_IF_VERSION 4`.
  - Watermark ABI: `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, `NUM_WM_RANGES`.
  - DPM ABI: `DpmClocks_t_dcn35` and `DpmClocks_t_dcn351`; the latter splits VCN clocks into `VClocks0/1` and `DClocks0/1`.
  - Table IDs such as `TABLE_WATERMARKS 1` and `TABLE_DPMCLOCKS 4`.
  - `display_idle_optimization_u` packs the idle-optimization bitfields sent to PMFW.
- Dependencies: `os_types.h`; external users also need `large_integer` and `enum dcn_zstate_support_state`.
- Integration role: shared ABI contract for GPU-memory watermark/DPM transfers and the typed front door for the wrappers implemented in `dcn35_smu.c`.
- Risks:
  - `#ifndef PMFW_DRIVER_IF_H` means include order can suppress these definitions if another PMFW header already defined that guard.
  - The comment says some content was copied and “may not be correct”; layout drift would corrupt DMA table interpretation.
  - The DCN35/DCN351 DPM structs differ materially, so using the wrong one is a binary-layout bug, not a compile-time bug.
- Study notes: this is effectively an embedded firmware ABI header, not just a C API header; field order and widths matter.
