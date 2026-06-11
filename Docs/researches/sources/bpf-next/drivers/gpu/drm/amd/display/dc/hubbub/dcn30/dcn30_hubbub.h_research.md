# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.h

Source group: `group-001423-680a923c5e7c`
Grouped report: `Docs/researches/groups/group-001423-680a923c5e7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/hubbub/dcn30/dcn30_hubbub.h`
- Purpose: DCN3.0 HUBBUB interface header. It extends earlier `dcn21_hubbub.h` definitions with DCN30 register lists, mask/shift lists, and public function declarations used by later ASIC variants.
- Important symbols/configuration: `HUBBUB_REG_LIST_DCN30` adds fractional urgent bandwidth and `REFCYC_PER_TRIP_TO_MEMORY_{A..D}` registers; `HUBBUB_MASK_SH_LIST_DCN30` maps those plus VM aperture/fault fields and watermark fields. `HUBBUB_REG_LIST_DCN3AG`/`HUBBUB_MASK_SH_LIST_DCN3AG` currently alias DCN21 lists.
- Dependencies: pulls inherited HUBBUB types/macros from `dcn21/dcn21_hubbub.h`; declared APIs depend on core structs like `dcn20_hubbub`, `hubbub`, `dc_context`, `dcn_hubbub_phys_addr_config`, `dc_dcc_surface_param`, `dc_surface_dcc_cap`.
- Integration role: this is the common base contract for DCN30-era implementations such as DCN301/31/32/35, especially for construction, watermark programming, DCC capability evaluation, VM setup, and register-state dumps.
- Risks/study notes: most behavior is macro-driven register plumbing, so correctness depends on exact register-field tables supplied elsewhere. This header also signals the transition from plain urgency/stutter handling toward richer VM fault and bandwidth-control programming.
