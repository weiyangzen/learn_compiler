## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.c`
- Purpose: stores generated EASF scaler coefficient tables and EASF-specific register lookup tables, then selects the correct set based on tap count and scale ratio.
- Important symbols: `easf_filter_*` arrays for 3/4/6 taps at 64 phases; parallel `_s1_12` tables converted from legacy S1.10; `scale_ratio_to_reg_value_lookup` tables for BF3 mode, reducer gains, ring gains, and 3-tap tilt/slope tuning.
- Integration role: `spl_dscl_get_easf_filter_coeffs_64p*()` returns static coefficient pointers; `spl_set_filters_data()` writes `dscl_prog_data->{filter_h,filter_v,...}` and switches between normal filters and EASF filters, notably using `recip_ratios` for EASF because the new coefficient convention is output/input.
- Dependencies and risks: depends on `spl_fixed31_32`, `dscl_prog_data`, `spl_scaler_data`, normal filter selection from `dc_spl_scl_filters.c`, and `SPL_BREAK_TO_DEBUGGER()`. All bucket selection uses `<`, so exact threshold ratios (for example `3/10`, `4/10`, `9/10`) fall into the next bucket; unsupported taps return `NULL`/`0` after a debug break. Study note: comments indicate these tables were MATLAB-generated.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_easf_filters.h`
- Purpose: public EASF scaler header for filter selection and EASF register-value helpers.
- Important symbols: `struct scale_ratio_to_reg_value_lookup` and the exported selectors such as `spl_get_v_bf3_mode()`, `spl_get_reducer_gain6()`, `spl_get_gainRing4()`, and `spl_dscl_get_easf_filter_coeffs_64p*()`.
- Integration role: defines the interface used by scaler-programming code to fetch both coefficient tables and per-ratio hardware tuning values.
- Risks/study notes: returned coefficient pointers have implicit sizes derived from tap count; the API exposes raw table selection only, so callers must already know the table layout and ratio convention.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.c`
- Purpose: stores the non-EASF DSCL filter kernels for 2-8 taps, 64 phases, using Modified Lanczos coefficients in S1.12 format.
- Important symbols: `filter_{2..8}tap_64p*` tables, grouped into coarse ratio buckets: upscale (`< 1.0`) and downscale buckets near `4/3`, `5/3`, and `>= 5/3`; `spl_dscl_get_filter_coeffs_64p()` dispatches by tap count.
- Integration role: baseline scaler filter provider used when EASF is disabled and also as the fallback path inside `spl_set_filters_data()`.
- Dependencies and risks: depends on fixed-point helpers and `SPL_BREAK_TO_DEBUGGER()`. Exact bucket boundaries again use `<`, so exact `1.0`, `4/3`, and `5/3` ratios move to the next table; `taps == 1` intentionally returns `NULL`, and invalid taps trip a debug break.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_scl_filters.h`
- Purpose: minimal public header for normal scaler filter lookup.
- Important symbols: single export `spl_dscl_get_filter_coeffs_64p(int taps, struct spl_fixed31_32 ratio)`.
- Integration role: shared contract between scaler parameter generation and the static coefficient tables in `dc_spl_scl_filters.c`.
- Risks/study notes: like the EASF API, size/format of the returned table is implicit rather than encoded in the interface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/dc_spl_types.h`
- Purpose: central type definition hub for SSPL scaler input, scratch state, and register-programming output.
- Important symbols: geometry/types (`spl_size`, `spl_rect`, `spl_ratios`, `spl_taps`), pipeline inputs (`basic_in`, `basic_out`, `spl_in`), scratch/output structs (`spl_scaler_data`, `spl_out`), and the large `dscl_prog_data` register mirror including raw filter pointers and all EASF/iSharp fields.
- Integration role: this is the ABI glue across scaler math, filter selection, sharpness/EASF policy, and later hardware programming.
- Dependencies and risks: depends on debug, OS, fixed-point, and custom-float headers. `dscl_prog_data` is very large and largely raw/unvalidated; many fields appear to rely on caller-side initialization discipline, and the stored filter pointers assume static table lifetime.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.c`
- Purpose: converts `spl_fixed31_32` values into compact hardware-oriented custom-float encodings.
- Important symbols: `spl_build_custom_float()` normalizes sign/exponent/mantissa with a biased exponent; `spl_setup_custom_float()` packs the bitfields; `spl_convert_to_custom_float_format()` is the public wrapper.
- Integration role: bridges software fixed-point math to hardware register formats described by `spl_custom_float_format`.
- Dependencies and risks: depends on fixed-point helpers and debug assertions. The implementation floors mantissas rather than rounding, underflow becomes zero, and exponent overflow is only caught by debug-time mask checks before clamping to the field width.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_custom_float.h`
- Purpose: declares the custom-float format/value structs and the converter API.
- Important symbols: `struct spl_custom_float_format { mantissa_bits, exponenta_bits, sign; }` and `spl_convert_to_custom_float_format()`.
- Integration role: shared format contract for any code emitting packed floating-point register values.
- Risks/study notes: bit ordering is implicit in the implementation: mantissa in low bits, exponent above it, optional sign at the top; the persistent `exponenta` spelling is part of the exposed API.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_debug.h`
- Purpose: defines the SSPL assertion/debug-break layer on top of kernel `WARN_ON` and optional KGDB support.
- Important symbols: `SPL_ASSERT_CRITICAL`, `SPL_ASSERT`, and `SPL_BREAK_TO_DEBUGGER()`.
- Integration role: used throughout math and filter code to flag impossible conditions without introducing full error handling paths.
- Risks/study notes: behavior is config-dependent: with `CONFIG_DEBUG_KERNEL_DC` and KGDB it can break into the debugger; otherwise failures may degrade to warnings only, so many “should never happen” paths are not hard stops in production builds.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.c`
- Purpose: implements the 31.32 fixed-point arithmetic, transcendental helpers, and register-format conversion utilities used by scaler code.
- Important symbols: `spl_fixpt_from_fraction`, `spl_fixpt_mul`, `spl_fixpt_sqr`, `spl_fixpt_recip`, `spl_fixpt_sinc/sin/cos`, `spl_fixpt_exp/log`, plus `spl_fixpt_u*d*` and `spl_fixpt_from_ux_dy()` conversion helpers.
- Integration role: foundational math layer for ratio comparisons, filter bucket selection, and packing hardware register values.
- Dependencies and risks: depends on kernel division wrappers from `spl_os_types.h`. Several comments admit limited validation (`exp`, `log`, `cos` normalization); invalid-domain handling is mostly assertions. The documented floor/ceil semantics do not match true mathematical floor/ceil for negative inputs because they operate on absolute value and reapply sign.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_fixpt31_32.h`
- Purpose: public fixed-point API and many inline operators/constants for the 31.32 numeric type.
- Important symbols: `struct spl_fixed31_32`, constants like `spl_fixpt_zero/half/one`, inline arithmetic/comparison helpers, declarations for non-inline math functions, and Ux.Dy conversion APIs.
- Integration role: every scaler ratio, threshold comparison, and coefficient-selection path in this subset depends on this header’s type and helpers.
- Risks/study notes: heavy reliance on assertions for overflow/underflow, duplicated `LLONG_MIN/MAX` fallback macros, and inline docs for `floor/round/ceil` are stronger than the actual negative-number behavior in the implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/sspl/spl_os_types.h`
- Purpose: thin kernel-facing portability layer for integer division helpers, swap/min macros, and symbol namespacing.
- Important symbols: `spl_div*_` wrappers, `spl_swap`, `spl_min`, and the `SPL_NAMESPACE()` macro built from `SPL_PFX_`.
- Integration role: gives SSPL code a stable local wrapper around Linux helpers and allows symbol-prefix rebinding at build time.
- Risks/study notes: namespace correctness depends on consistent `SPL_PFX_` definition across compilation units; the header is Linux-kernel specific because it directly includes kernel headers and types.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv.h`
- Purpose: main public interface for the DMUB/DMCUB service layer, covering firmware memory layout, hardware init, command transport, notifications, diagnostics, and power-state tracking.
- Important symbols: status/ASIC/window/notification enums; region and framebuffer structs; `dmub_srv_base_funcs` and `dmub_srv_hw_funcs` vtables; `dmub_srv_create_params`; the large `struct dmub_srv`; and the command/wait/query APIs such as `dmub_srv_hw_init()`, `dmub_srv_fb_cmd_queue()`, `dmub_srv_wait_for_idle()`, and GPINT helpers.
- Integration role: separate from SSPL scaler math, this is the display microcontroller control surface that higher display code uses for firmware-backed operations.
- Dependencies and risks: depends on `inc/dmub_cmd.h` and `dc/dc_types.h`. The header explicitly states the interface is not thread-safe; many public structs expose internal state and large function-pointer tables, so ABI drift or partial initialization would be high risk.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv_stat.h`
- Purpose: declares the notification/stat path that can be called without taking DAL/DC locks.
- Important symbols: `dmub_srv_stat_get_notification(struct dmub_srv *, struct dmub_notification *)`.
- Integration role: read-side helper for polling or draining DMUB outbox notifications with tighter concurrency constraints than the main service API.
- Risks/study notes: the header’s own comment narrows what state may be touched; callers should treat this as a constrained lockless side interface, not a general DMUB access path.
