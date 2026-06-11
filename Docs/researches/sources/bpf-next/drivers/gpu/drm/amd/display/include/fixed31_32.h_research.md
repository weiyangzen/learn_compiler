# Research: sources/bpf-next/drivers/gpu/drm/amd/display/include/fixed31_32.h

Source group: `group-001450-51a253b146ad`
Grouped report: `Docs/researches/groups/group-001450-51a253b146ad_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/fixed31_32.h`
Purpose: public fixed-point math API for DAL display code using signed 31.32 format (`struct fixed31_32 { long long value; }`).

Important symbols/configuration: constants (`dc_fixpt_zero/epsilon/half/one`), inline constructors/comparators/arithmetic, declared higher-cost ops (`dc_fixpt_mul`, `dc_fixpt_exp`, `dc_fixpt_log`, trig/reciprocal), and hardware-format conversion helpers (`dc_fixpt_u4d19`, `u0d19`, `s4d19`, etc.). Overflow protection is assert-based via `ASSERT(...)`, not error-return based.

Dependencies/integration: low-level utility consumed by color math and likely timing/scaler code; assumes `bool`, `ASSERT`, and integer macros/types come from surrounding kernel/DAL headers.

Risks: `LLONG_MIN/MAX` are redundantly defined twice; negative-value semantics for `dc_fixpt_floor`, `dc_fixpt_round`, and `dc_fixpt_ceil` do not match mathematical floor/ceil for negatives; many domain limits are documented but unenforced at runtime (`log`, `pow`, trig ranges); shift/add/sub rely on assertions, so release behavior depends on build config.

Study notes: treat this as the numeric substrate for color/gamma code. Declared-but-not-defined functions here are the real implementation boundary to inspect next if numeric behavior matters.
