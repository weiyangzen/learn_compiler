## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/calcs_logger.h`
- Purpose: header-local debug dump helpers for AMD display bandwidth calculator state. `print_bw_calcs_dceip`, `print_bw_calcs_vbios`, and `print_bw_calcs_data` serialize large input/result structs to `DC_LOG_BANDWIDTH_CALCS`.
- Important symbols/config: `DC_LOGGER` aliases `ctx->logger`; logging depends on `DC_LOG_BANDWIDTH_CALCS`. Fixed-point fields are rendered through `bw_fixed_to_int`. Array traversal is driven by `maximum_number_of_surfaces`, hardcoded `3 x 8` matrices, and a 6-entry urgent-latency array.
- Dependencies: requires visible definitions for `struct dc_context`, `bw_calcs_dceip`, `bw_calcs_vbios`, `bw_calcs_data`, `bw_fixed_to_int`, `maximum_number_of_surfaces`, and the logging macro. No includes appear here, so this header relies on prior include ordering.
- Integration role: pure observability/support code for bandwidth-model bring-up or regression triage; it exposes internal calculator state without changing behavior.
- Risks: functions are `static` in a header, so every including translation unit gets its own copy; log volume is extremely high; formatting is manually maintained and easy to desynchronize from struct layout; `print_bw_calcs_vbios` logs `memory_type` twice; `%d` is used for many `uint32_t` fields; `DC_LOGGER` is defined but not used in this snippet.
- Study notes: the file is effectively a schema map of the bandwidth model. `bw_calcs_data` appears to mix global knobs, per-surface state, and multi-scenario timing matrices, which is useful for reconstructing the calculator’s data model.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.c`
- Purpose: numeric conversion utilities between AMD’s `fixed31_32` representation and hardware-oriented packed integer formats, plus a small rational reduction helper.
- Important symbols/config: `fixed_point_to_int_frac()` encodes signed fixed-point into an `integer_bits + fractional_bits + sign` layout; `convert_float_matrix()` clamps and converts arrays to S2D13 register words; `convert_hw_matrix()` reverses that into `fixed31_32`; `reduce_fraction()` normalizes `num/den` using `find_gcd()`. `DIVIDER`, `S2D13_MIN`, and `S2D13_MAX` define matrix conversion bounds.
- Dependencies: uses `dm_services.h` and `basics/conversion.h`, plus the `dc_fixpt_*` API (`floor`, `round`, `mul_int`, `clamp`, `recip`, `from_fraction`, `neg`, etc.). `FIXED31_32_BITS_PER_FRACTIONAL_PART` is required for reverse conversion.
- Integration role: shared low-level glue between abstract display math and register programming. `dc_common.c` directly consumes `fixed_point_to_int_frac()`, and matrix conversion is positioned for CSC/color hardware programming.
- Risks: boundary handling in `fixed_point_to_int_frac()` deserves scrutiny because `(1 / divisor)` is integer division and collapses to zero for fractional formats; the saturation path is non-obvious and depends heavily on `dc_fixpt_floor()` semantics. `reduce_fraction()` has no zero-denominator guard. The S2D13 comment says `[-3.00...0.9999]` but `S2D13_MAX` is defined as positive `3`, so the documented range and code disagree.
- Study notes: `int_frac_to_fixed_point()` treats the stored sign as a separate sign bit rather than two’s complement. This file is central if you need to understand register encoding conventions used by the display block.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/conversion.h`
- Purpose: public interface for the conversion helpers in `conversion.c`.
- Important symbols/config: exports `fixed_point_to_int_frac()`, `convert_float_matrix()`, `reduce_fraction()`, and `convert_hw_matrix()`. Also defines `static inline unsigned int log_2(unsigned int num)` as a thin wrapper over `ilog2(num)`.
- Dependencies: includes `include/fixed31_32.h`; relies on `ilog2` being available from transitive kernel headers rather than including it directly here.
- Integration role: shared utility header for code that needs fixed-point/register conversion without depending on the full implementation details.
- Risks: `log_2()` inherits `ilog2` semantics, including undefined/problematic behavior for zero on many kernel call sites; the header itself does not document valid domains. API names are generic, so caller context matters when auditing usage.
- Study notes: this is a narrow contract layer; most behavioral details live in `conversion.c`, especially bit-layout conventions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/custom_float.c`
- Purpose: converts `fixed31_32` values into a configurable packed “custom float” encoding described by `struct custom_float_format`.
- Important symbols/config: `build_custom_float()` normalizes sign, exponent bias, and mantissa; `setup_custom_float()` packs fields bitwise into a `uint32_t`; `convert_to_custom_float_format()` is the exported wrapper. Format control comes from `format->sign`, `format->mantissa_bits`, and `format->exponenta_bits`.
- Dependencies: requires `dm_services.h`, `custom_float.h`, and the `dc_fixpt_*` helpers. Debug validation uses `BREAK_TO_DEBUGGER()`.
- Integration role: ABI/register-tooling helper for hardware blocks that use non-IEEE mini-float encodings instead of plain integers or `fixed31_32`.
- Risks: there is no NaN/Inf/subnormal handling; underflow is rounded to zero; precision is truncated via `dc_fixpt_floor()` rather than rounded; naming uses `exponenta` consistently, which is likely a long-lived typo but part of the local API. The verification masks use `bits + 1`, while the pack loops only emit `bits`, which is worth checking for off-by-one intent versus latent bug.
- Study notes: the normalization threshold `mantissa_constant_plus_max_fraction` defines the representable `[1, 2)` mantissa window after shifting. Negative values are only representable if `format->sign` is set; otherwise the sign is dropped.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/dc_common.c`
- Purpose: small display-core helpers for color-space classification, pipe-tree visibility, and prescale parameter generation.
- Important symbols/config: `is_rgb_cspace()` classifies `enum dc_color_space`; `is_lower_pipe_tree_visible()`, `is_upper_pipe_tree_visible()`, and `is_pipe_tree_visible()` recursively inspect `pipe_ctx`/`plane_state->visible`; `build_prescale_params()` computes three identical scale channels or falls back to `0x2000`.
- Dependencies: includes `core_types.h`, `dc_common.h`, and `basics/conversion.h`. Uses `BREAK_TO_DEBUGGER()`, `dc_fixpt_mul()`, `dc_fixpt_from_fraction()`, and `fixed_point_to_int_frac()`.
- Integration role: common utility code reused by higher display-pipeline logic. `build_prescale_params()` bridges plane-state/color-adjustment metadata into hardware-ready scale fields.
- Risks: visibility helpers assume the pipe graph is acyclic; malformed links would recurse indefinitely. `is_rgb_cspace()` defaults to debugger break on unknown enum values, so enum growth requires maintenance. `build_prescale_params()` hardcodes `0x2000` as identity and applies scaling only for a narrow set of video-format conditions.
- Study notes: the prescale path multiplies `coeff_reduction_factor` by `256/255` before S2D13 conversion, implying a hardware-specific bias/normalization correction rather than a raw coefficient pass-through.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/basics/dc_common.h`
- Purpose: declarations for the small common helpers implemented in `dc_common.c`.
- Important symbols/config: exposes the RGB-color-space predicate, three visibility walkers, and `build_prescale_params(struct dc_bias_and_scale *, const struct dc_plane_state *)`.
- Dependencies: includes `core_types.h`, so callers get the relevant enum/struct declarations from the display core type layer.
- Integration role: shared header for display-core call sites that need these utility predicates without pulling in implementation details.
- Risks: the API surface is simple but lightly documented; recursion behavior and enum-maintenance expectations are not captured in comments, so correctness depends on callers understanding the surrounding data structures.
- Study notes: this header is mostly a routing point; the meaningful behavior and hardware assumptions sit in `dc_common.c`.
