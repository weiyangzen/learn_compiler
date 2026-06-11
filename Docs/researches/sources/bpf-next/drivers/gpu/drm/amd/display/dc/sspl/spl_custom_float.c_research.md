# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.c

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.c`
- Purpose: converts `spl_fixed31_32` values into compact hardware-oriented custom-float encodings.
- Important symbols: `spl_build_custom_float()` normalizes sign/exponent/mantissa with a biased exponent; `spl_setup_custom_float()` packs the bitfields; `spl_convert_to_custom_float_format()` is the public wrapper.
- Integration role: bridges software fixed-point math to hardware register formats described by `spl_custom_float_format`.
- Dependencies and risks: depends on fixed-point helpers and debug assertions. The implementation floors mantissas rather than rounding, underflow becomes zero, and exponent overflow is only caught by debug-time mask checks before clamping to the field width.
