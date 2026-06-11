# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/custom_float.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/custom_float.h`
- Thin interface for converting `fixed31_32` values into a hardware-specific custom float encoding.
- Exposes one function, `convert_to_custom_float_format()`, and depends on `bw_fixed.h`, `hw_shared.h`, and `opp.h` for the custom float format definition.
- Integration/risk notes: likely used when programming registers that take packed floating-point fields rather than native integers. Study note: actual rounding/range behavior is entirely in the unseen implementation, so call sites must treat failures carefully.
