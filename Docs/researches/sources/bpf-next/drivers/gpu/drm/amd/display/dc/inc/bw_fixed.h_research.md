# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/bw_fixed.h

Source group: `group-001431-3c223e11ae97`
Grouped report: `Docs/researches/groups/group-001431-3c223e11ae97_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/bw_fixed.h`
- Defines the fixed-point arithmetic type used by older bandwidth calculators: `struct bw_fixed { int64_t value; }` with 24 fractional bits.
- Key symbols are `BW_FIXED_BITS_PER_FRACTIONAL_PART`, range guards `BW_FIXED_MIN_I32`/`MAX_I32`, conversion helpers (`bw_int_to_fixed`, `bw_fixed_to_int`, `fixed31_32_to_bw_fixed`), arithmetic/comparison helpers, and declarations for non-inline heavy ops like `bw_mul`, `bw_floor2`, `bw_ceil2`, `bw_frc_to_fixed`.
- Integration/risk notes: used by DCE/DCN bandwidth code; relies on kernel helpers like `BUILD_BUG_ON` and `div64_u64_rem`. Risks are overflow/precision loss, especially in `bw_mod` using unsigned division on raw values, and sign/scale mistakes when mixing with other fixed formats.
