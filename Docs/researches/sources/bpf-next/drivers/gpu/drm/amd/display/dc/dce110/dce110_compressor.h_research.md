# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce110/dce110_compressor.h`
Purpose: declares the DCE110 compressor object, register-offset helper struct, lifecycle methods, and FBC/LPT-related API surface. Important symbols are `TO_DCE110_COMPRESSOR`, `struct dce110_compressor_reg_offsets`, `struct dce110_compressor`, and the FBC function prototypes that match the `.c` implementation. Dependencies are the abstract `compressor.h` interface and generic DC context types. Integration role: constructor/API boundary for resource code instantiating DCE110 compression support. Study note: the header advertises LPT operations (`enable_lpt`, `disable_lpt`, etc.) but the provided implementation file only covers FBC, so those declarations either belong to code outside this prompt or are unused legacy surface.
