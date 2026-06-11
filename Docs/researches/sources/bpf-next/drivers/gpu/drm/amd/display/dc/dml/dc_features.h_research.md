# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dc_features.h

Source group: `group-001398-e55c814282cf`
Grouped report: `Docs/researches/groups/group-001398-e55c814282cf_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml/dc_features.h`
- Purpose: compile-time feature manifest for the display block configuration, expressed entirely as preprocessor macros.
- Important symbols/configuration: defines topology and capability counts such as `DC__NUM_DPP 4`, `DC__NUM_OPP 4`, `DC__NUM_OTG 4`, `DC__NUM_PIPES 4`, `DC__NUM_DWB 2`, `DC__NUM_DSC 0`, `DC__ODM_PRESENT 0`, plus many presence flags (`*_PRESENT`, `*_MEM_PG`) and maxima (`*_MAX`). `DC__VOLTAGE_STATES 40` sets the upper bound for ASIC voltage-state tables.
- Dependencies: no code-level dependencies in this file; consumers are whatever headers/C files include it for conditional compilation or static sizing.
- Integration role: acts as generated hardware metadata for DCN1-era builds, complementing runtime resource tables with preprocessor-visible constants.
- Risks: duplication-heavy format (`VALUE`, `VALUE__N`, `INDEX_PRESENT`, `MAX`) is easy to desynchronize if regeneration is wrong; this header encodes a specific ASIC profile, so reusing it across variants without matching runtime data would be hazardous.
- Study notes: treat it as declarative input, not logic. The useful research angle is which dimensions are fixed at compile time versus patched at runtime elsewhere (`dcn_calcs.c`, FPU files, firmware clock tables).
