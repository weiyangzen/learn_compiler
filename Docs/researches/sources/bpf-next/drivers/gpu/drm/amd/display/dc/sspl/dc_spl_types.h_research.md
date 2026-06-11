# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_types.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_types.h`
- Purpose: central type definition hub for SSPL scaler input, scratch state, and register-programming output.
- Important symbols: geometry/types (`spl_size`, `spl_rect`, `spl_ratios`, `spl_taps`), pipeline inputs (`basic_in`, `basic_out`, `spl_in`), scratch/output structs (`spl_scaler_data`, `spl_out`), and the large `dscl_prog_data` register mirror including raw filter pointers and all EASF/iSharp fields.
- Integration role: this is the ABI glue across scaler math, filter selection, sharpness/EASF policy, and later hardware programming.
- Dependencies and risks: depends on debug, OS, fixed-point, and custom-float headers. `dscl_prog_data` is very large and largely raw/unvalidated; many fields appear to rely on caller-side initialization discipline, and the stored filter pointers assume static table lifetime.
