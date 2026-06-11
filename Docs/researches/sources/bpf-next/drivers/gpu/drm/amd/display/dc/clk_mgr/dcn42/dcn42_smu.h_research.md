# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.h

Source group: `group-001383-5e31aad1bc10`
Grouped report: `Docs/researches/groups/group-001383-5e31aad1bc10_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.h`
- Purpose: local PMFW ABI header for DCN4.2, including DMA table formats and SMU wrapper declarations.
- Important symbols/configuration:
  - `PMFW_DRIVER_IF_VERSION 7`.
  - Watermark ABI: `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, `NUM_WM_RANGES`.
  - DPM ABI: `DpmClocks_t_dcn42` with display, SoC, VCN, FCLK, voltage, and memory-Pstate arrays.
  - Table IDs: `TABLE_WATERMARKS 1`, `TABLE_DPMCLOCKS 4`.
  - `display_idle_optimization_u` bit-pack used for low-power display-off requests.
- Dependencies: `os_types.h`; callers also rely on `large_integer` and `enum dcn_zstate_support_state` coming from other headers.
- Integration role: binary-contract header for the GART DMA tables used by `dcn42_get_smu_clocks()` and watermark uploads, plus prototypes for the SMU wrapper functions.
- Risks:
  - `#ifndef PMFW_DRIVER_IF_H` again makes include order part of correctness.
  - The header declares `dcn42_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn()` but the visible implementation file does not define it.
  - As with the other PMFW headers, any field-order drift is an ABI bug.
- Study notes: this header stays close to the DCN35-style PMFW interface, but with a newer interface version and no DCN351-style alternate DPM struct.
