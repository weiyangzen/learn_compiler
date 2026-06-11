# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_transform.h

Source group: `group-001392-ec595458a84a`
Grouped report: `Docs/researches/groups/group-001392-ec595458a84a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dce/dce_transform.h`
Purpose: declares the DCE transform object, register lists, mask/shift metadata, scaler init structs, filter-type enum, and constructor/exported helper prototypes. Important configuration lives in `LB_TOTAL_NUMBER_OF_ENTRIES`, `LB_BITS_PER_ENTRY`, the `XFM_COMMON_REG_LIST*` and `XFM_COMMON_MASK_SH_LIST*` macros, and the `XFM_REG_FIELD_LIST` metamacro that keeps shift/mask structs aligned. Dependencies are `transform.h`, the broader DC register-description macro system, and optional SI-specific compilation. Integration role: like the stream-encoder header, this file separates generic transform logic from ASIC register tables and exposes a stable constructor boundary for resource code. Risks/study notes: the header mixes DCE6, DCE8/10/11, and SOC-style register naming in one place, so choosing the wrong macro family would compile but misprogram hardware; `struct dce_transform` caches filter pointers and capability flags, which the `.c` logic assumes persist across calls.
