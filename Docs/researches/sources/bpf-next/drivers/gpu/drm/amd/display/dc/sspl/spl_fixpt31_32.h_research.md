# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.h`
- Purpose: public fixed-point API and many inline operators/constants for the 31.32 numeric type.
- Important symbols: `struct spl_fixed31_32`, constants like `spl_fixpt_zero/half/one`, inline arithmetic/comparison helpers, declarations for non-inline math functions, and Ux.Dy conversion APIs.
- Integration role: every scaler ratio, threshold comparison, and coefficient-selection path in this subset depends on this header’s type and helpers.
- Risks/study notes: heavy reliance on assertions for overflow/underflow, duplicated `LLONG_MIN/MAX` fallback macros, and inline docs for `floor/round/ceil` are stronger than the actual negative-number behavior in the implementation.
