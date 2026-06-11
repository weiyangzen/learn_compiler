# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.c

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.c`
- Purpose: implements the 31.32 fixed-point arithmetic, transcendental helpers, and register-format conversion utilities used by scaler code.
- Important symbols: `spl_fixpt_from_fraction`, `spl_fixpt_mul`, `spl_fixpt_sqr`, `spl_fixpt_recip`, `spl_fixpt_sinc/sin/cos`, `spl_fixpt_exp/log`, plus `spl_fixpt_u*d*` and `spl_fixpt_from_ux_dy()` conversion helpers.
- Integration role: foundational math layer for ratio comparisons, filter bucket selection, and packing hardware register values.
- Dependencies and risks: depends on kernel division wrappers from `spl_os_types.h`. Several comments admit limited validation (`exp`, `log`, `cos` normalization); invalid-domain handling is mostly assertions. The documented floor/ceil semantics do not match true mathematical floor/ceil for negative inputs because they operate on absolute value and reapply sign.
