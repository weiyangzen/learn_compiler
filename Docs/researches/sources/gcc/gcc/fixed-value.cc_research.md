# Research: sources/gcc/gcc/fixed-value.cc

## Purpose
This implementation provides GCC's fixed-point constant value operations. It constructs, converts, formats, compares, hashes, and performs arithmetic on `FIXED_VALUE_TYPE` values using GCC machine modes to determine signedness, integer bits, and fractional bits. The file is the executable counterpart to `fixed-value.h` and supports front-end parsing, tree construction, constant folding, and RTL constant creation for fixed-point modes.

## Important APIs/Data Structures
- `FIXED_VALUE_TYPE` is operated on as a pair of `double_int data` and `mode`; the mode determines how many bits are meaningful and whether extension is signed or unsigned.
- `fixed_identical` and `fixed_hash` implement bitwise identity and hash support for fixed constants.
- `fixed_from_double_int`, `fixed_from_string`, and `fixed_to_decimal` translate between raw integer payloads, textual constants, and decimal rendering.
- `fixed_arithmetic` dispatches tree-code arithmetic for negation, addition, subtraction, multiplication, division, and shifts.
- `fixed_compare` evaluates fixed-point comparisons for equality and ordering.
- `fixed_convert`, `fixed_convert_from_int`, `fixed_convert_from_real`, and `real_convert_from_fixed` implement cross-mode and integer/real conversions.
- Internal helpers include `check_real_for_fixed_mode`, `fixed_saturate1`, `fixed_saturate2`, `get_fixed_sign_bit`, and operation-specific helpers such as `do_fixed_add`, `do_fixed_multiply`, `do_fixed_divide`, `do_fixed_shift`, and `do_fixed_neg`.

## Control Flow
String and real conversion first scale real values by `2^FBIT`, convert to integer storage, then range-check against mode-specific fixed-point limits. The special `_Fract` value equal to one is mapped to the maximum representable fractional value, while out-of-range constants can emit `OPT_Woverflow` diagnostics.

Arithmetic routes through `fixed_arithmetic`, which checks matching modes for binary operations and delegates to a helper. Add/subtract detect unsigned wrap or signed sign-bit overflow. Multiplication and division use a simple `double_int` path for precisions up to one host wide integer, and a two-`double_int` path for wider fixed-point results. Left shifts may use one or two `double_int` temporaries; right shifts do not saturate. All public arithmetic paths re-extend the result to the exact mode width before returning.

Conversion paths compare source and destination fractional widths. Increasing fractional precision left-shifts into a high/low pair and checks saturation with `fixed_saturate2`; decreasing precision right-shifts and checks with `fixed_saturate1`. Signed/unsigned conversions are handled explicitly so negative signed inputs to unsigned modes become zero under saturation, and unsigned inputs too large for signed modes become signed maximum under saturation.

## Dependencies
- Includes `config.h`, `system.h`, `coretypes.h`, `tm.h`, `tree.h`, and `diagnostic-core.h`.
- Relies on GCC mode queries and predicates such as `GET_MODE_IBIT`, `GET_MODE_FBIT`, `GET_MODE_PRECISION`, `SIGNED_FIXED_POINT_MODE_P`, `UNSIGNED_FIXED_POINT_MODE_P`, `ALL_FRACT_MODE_P`, and `ALL_ACCUM_MODE_P`.
- Uses GCC numeric infrastructure: `double_int`, `wide_int`, `REAL_VALUE_TYPE`, `real_*` helpers, tree codes such as `PLUS_EXPR`, and diagnostics via `warning`.

## Integration Points
- Implements declarations from `fixed-value.h`, which are consumed by tree, folding, and RTL code that needs fixed-point constants.
- `build_fixed` is declared in the header as implemented in `tree.cc`; this file provides the value operations that feed such tree nodes.
- `const_fixed_from_fixed_value` is declared elsewhere and combines with `fixed_from_double_int` through the inline header wrapper.
- The use of `tree_code` operation codes ties fixed-point arithmetic and comparison directly into GCC's constant-expression machinery.

## Risks
- Correctness depends on exact mode bit accounting: sign bit, integer bits, and fractional bits must be extended or truncated consistently after every operation.
- Saturating and non-saturating paths intentionally differ; callers must interpret a `true` return as overflow only when saturation was not requested.
- Wide multiplication and division manually split and combine two-`double_int` values, making carry, sign adjustment, and shift-boundary cases high risk.
- Fixed-point constants at the maximum-plus-epsilon boundary have special behavior for fract versus accum modes, so changes to range checks can affect language-visible diagnostics and values.
- Division has no explicit zero-divisor handling in the local helper, so callers are expected to avoid invalid constant divisions or rely on lower-level behavior.

## Test/Build Signals
- Compile-time coverage should exercise all fixed-point machine-mode predicates and host-width branches.
- Useful behavioral tests include fixed literal parsing near min/max, `_Fract` one-to-maximum mapping, signed and unsigned saturation, cross-mode conversion, and wide-mode multiply/divide.
- Diagnostic tests should check that overflow warnings are emitted for large fixed constants but not for the special fractional one case.
- Build failures would most likely arise from mode predicate or numeric helper interface changes in GCC core headers.
