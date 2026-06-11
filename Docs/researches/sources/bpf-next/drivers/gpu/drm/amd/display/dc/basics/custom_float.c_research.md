# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/custom_float.c

Source group: `group-001377-12754a7ae67f`
Grouped report: `Docs/researches/groups/group-001377-12754a7ae67f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/custom_float.c`
- Purpose: converts `fixed31_32` values into a configurable packed “custom float” encoding described by `struct custom_float_format`.
- Important symbols/config: `build_custom_float()` normalizes sign, exponent bias, and mantissa; `setup_custom_float()` packs fields bitwise into a `uint32_t`; `convert_to_custom_float_format()` is the exported wrapper. Format control comes from `format->sign`, `format->mantissa_bits`, and `format->exponenta_bits`.
- Dependencies: requires `dm_services.h`, `custom_float.h`, and the `dc_fixpt_*` helpers. Debug validation uses `BREAK_TO_DEBUGGER()`.
- Integration role: ABI/register-tooling helper for hardware blocks that use non-IEEE mini-float encodings instead of plain integers or `fixed31_32`.
- Risks: there is no NaN/Inf/subnormal handling; underflow is rounded to zero; precision is truncated via `dc_fixpt_floor()` rather than rounded; naming uses `exponenta` consistently, which is likely a long-lived typo but part of the local API. The verification masks use `bits + 1`, while the pack loops only emit `bits`, which is worth checking for off-by-one intent versus latent bug.
- Study notes: the normalization threshold `mantissa_constant_plus_max_fraction` defines the representable `[1, 2)` mantissa window after shifting. Negative values are only representable if `format->sign` is set; otherwise the sign is dropped.
