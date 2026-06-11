# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.h

Source group: `group-001391-3c7e0459a6bb`
Grouped report: `Docs/researches/groups/group-001391-3c7e0459a6bb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_ipp.h`
- Purpose: header-only register map and constructor surface for the DCE input pixel processor (`struct dce_ipp`), wrapping the generic `input_pixel_processor` from `ipp.h`.
- Important symbols: `TO_DCE_IPP`, `IPP_*_REG_LIST_*` macros for per-ASIC register lists, `IPP_*_MASK_SH_LIST_*` macros for field masks/shifts, and `IPP_REG_FIELD_LIST(type)` which drives both `dce_ipp_shift` and `dce_ipp_mask`.
- Dependencies/integration: depends on `ipp.h`, `container_of`, and register-generation macros like `SRI`/`SRI`; this header is the schema that ASIC-specific source files use to populate `dce_ipp_registers`, `dce_ipp_shift`, and `dce_ipp_mask`.
- Risks/study notes: heavily macro-driven and split by ASIC generation (`DCE60`, `DCE100`, `DCE110`, `DCE120`); correctness depends on matching the right register list/mask list pair. `CONFIG_DRM_AMD_DC_SI` gates DCE6 support, so build configuration changes the ABI surface.
