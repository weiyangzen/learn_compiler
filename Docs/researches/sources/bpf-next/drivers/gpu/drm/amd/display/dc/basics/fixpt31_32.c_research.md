# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/fixpt31_32.c

Source group: `group-001378-3910b5ccad3f`
Grouped report: `Docs/researches/groups/group-001378-3910b5ccad3f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/fixpt31_32.c`
- Purpose: provides 31.32 fixed-point math primitives used by display calculations and hardware register packing.
- Important symbols: `dc_fixpt_from_fraction()`, `dc_fixpt_mul()`, `dc_fixpt_sqr()`, `dc_fixpt_recip()`, trigonometric/exponential/log helpers (`dc_fixpt_sinc`, `dc_fixpt_sin`, `dc_fixpt_cos`, `dc_fixpt_exp`, `dc_fixpt_log`), and format conversion helpers such as `dc_fixpt_u4d19()`, `dc_fixpt_clamp_u0d14()`, `dc_fixpt_from_ux_dy()`.
- Dependencies: `include/fixed31_32.h` for the fixed-point type, constants, and helper APIs; `dm_services.h` for `ASSERT`; kernel 64-bit division helpers `div64_u64_rem()` and `div64_s64()`.
- Integration role: this is numeric infrastructure for the DC subsystem. The `ux_dy`/`clamp_ux_dy` family explicitly targets hardware programming formats like scaler coefficients and register fields, while the transcendental helpers support geometry/scaling math elsewhere.
- Implementation notes: arithmetic is done by splitting integer/fractional halves with `GET_INTEGER_PART` and `GET_FRACTIONAL_PART`; multiplication rounds the low product using `dc_fixpt_half`; `exp()` reduces via `ln(2)` and shifts; `log()` uses iterative refinement based on `exp()`.
- Risks: many error cases rely on `ASSERT` rather than runtime handling, including positive-only assumptions for `log()` and implicit nonzero denominator/divisor requirements; `dc_fixpt_cos()` explicitly lacks argument normalization; the Taylor/Newton implementations carry TODOs and are approximation-oriented rather than numerically hardened.
- Study notes: the most ABI-relevant part is the integer-format packing/unpacking at the end of the file. If researching register programming, start with `ux_dy()` and the `dc_fixpt_u*d*` wrappers before the transcendental code.
