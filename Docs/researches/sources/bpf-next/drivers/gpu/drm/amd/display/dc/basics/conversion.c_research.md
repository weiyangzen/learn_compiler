# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.c

Source group: `group-001377-12754a7ae67f`
Grouped report: `Docs/researches/groups/group-001377-12754a7ae67f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.c`
- Purpose: numeric conversion utilities between AMD’s `fixed31_32` representation and hardware-oriented packed integer formats, plus a small rational reduction helper.
- Important symbols/config: `fixed_point_to_int_frac()` encodes signed fixed-point into an `integer_bits + fractional_bits + sign` layout; `convert_float_matrix()` clamps and converts arrays to S2D13 register words; `convert_hw_matrix()` reverses that into `fixed31_32`; `reduce_fraction()` normalizes `num/den` using `find_gcd()`. `DIVIDER`, `S2D13_MIN`, and `S2D13_MAX` define matrix conversion bounds.
- Dependencies: uses `dm_services.h` and `basics/conversion.h`, plus the `dc_fixpt_*` API (`floor`, `round`, `mul_int`, `clamp`, `recip`, `from_fraction`, `neg`, etc.). `FIXED31_32_BITS_PER_FRACTIONAL_PART` is required for reverse conversion.
- Integration role: shared low-level glue between abstract display math and register programming. `dc_common.c` directly consumes `fixed_point_to_int_frac()`, and matrix conversion is positioned for CSC/color hardware programming.
- Risks: boundary handling in `fixed_point_to_int_frac()` deserves scrutiny because `(1 / divisor)` is integer division and collapses to zero for fractional formats; the saturation path is non-obvious and depends heavily on `dc_fixpt_floor()` semantics. `reduce_fraction()` has no zero-denominator guard. The S2D13 comment says `[-3.00...0.9999]` but `S2D13_MAX` is defined as positive `3`, so the documented range and code disagree.
- Study notes: `int_frac_to_fixed_point()` treats the stored sign as a separate sign bit rather than two’s complement. This file is central if you need to understand register encoding conventions used by the display block.
