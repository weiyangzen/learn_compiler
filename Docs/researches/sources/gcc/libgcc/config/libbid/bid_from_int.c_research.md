# Research: sources/gcc/libgcc/config/libbid/bid_from_int.c

## Purpose
`bid_from_int.c` implements integer-to-decimal constructors for BID64 and BID128. It handles exact packing for values that fit directly in the target decimal significand and performs rounded conversion for larger 64-bit integers targeting decimal64.

## Important APIs/Data Structures
- Decimal64 constructors:
  - `bid64_from_int32`
  - `bid64_from_uint32`
  - `bid64_from_int64`
  - `bid64_from_uint64`
- Decimal128 constructors:
  - `bid128_from_int32`
  - `bid128_from_uint32`
  - `bid128_from_int64`
  - `bid128_from_uint64`
- Important constants/flags used by the logic:
  - `BID64_SIG_MAX`
  - `SIGNMASK32`, `SIGNMASK64`
  - `INEXACT_EXCEPTION`
  - rounding modes such as `ROUNDING_TO_NEAREST`, `ROUNDING_UP`, `ROUNDING_DOWN`, `ROUNDING_TO_ZERO`, `ROUNDING_TIES_AWAY`
- Important helper routines invoked:
  - `round64_2_18`
  - `round128_19_38`

## Control Flow
The file has two distinct behaviors.

For 32-bit inputs and all decimal128 constructors:
1. Determine sign.
2. If negative, form the absolute value with two's-complement logic.
3. Pack the coefficient directly with exponent zero.
4. Return exactly; no flag updates or rounding corrections are needed.

For `bid64_from_int64` / `bid64_from_uint64`:
1. Normalize sign and absolute value.
2. If the absolute value is at most `10^16 - 1`, pack it exactly into BID64.
3. Otherwise determine the decimal digit count bucket (`17` through `20`) and how many least-significant digits must be removed.
4. Call `round64_2_18` or `round128_19_38` to obtain a rounded coefficient plus metadata describing midpoint/inexact status.
5. Raise `INEXACT_EXCEPTION` if any discarded information was non-zero or midpoint-related.
6. If the active rounding mode is not nearest, adjust the rounded-nearest result upward or downward according to sign and rounding policy.
7. Detect decade-crossing corrections such as `10^16` rolling to `10^15` with a larger exponent.
8. Pack the final coefficient with exponent bias `398`.

## Dependencies
- Includes `bid_internal.h`.
- Depends on the rounding helper ecosystem declared elsewhere in `libbid`, especially the `round64_2_18` and `round128_19_38` entry points and the data tables they use.
- Uses the exception-flag and rounding-mode parameter macros defined by `bid_conf.h` through `bid_internal.h`.

## Integration Points
- This is the construction path behind public decimal-from-integer APIs for decimal64 and decimal128.
- The decimal64 64-bit constructors integrate with global status/rounding state by mutating `*pfpsf` and consulting `rnd_mode`.
- The exact decimal128 constructors complement `bid_dpd.c` and other encoding logic by producing canonical BID values from native integers.

## Risks
- The decimal64 64-bit rounding path is branch-heavy and uses hand-coded boundary constants for `10^17`, `10^18`, `10^19`, and `10^20`; mistakes here would show up only near thresholds.
- Signed minimum values rely on explicit two's-complement absolute-value formation, so portability assumes the integer model used by the rest of GCC targets.
- The post-rounding correction logic has special-case decade rollover handling. That is an area where off-by-one errors are plausible.
- Decimal128 constructors appear much simpler because every 32-bit or 64-bit integer fits exactly in a 34-digit significand; if that assumption changed for wider sources, this file would need a different path.

## Test/Build Signals
- High-value runtime tests include:
  - `INT32_MIN`, `INT64_MIN`, `UINT64_MAX`
  - values around `2^53` where decimal64 switches encoding layout
  - values at `10^16 - 1`, `10^16`, `10^17 - 1`, `10^19`, and `10^20 - 1`
  - all rounding modes for inexact decimal64 64-bit conversions
  - confirmation that exact decimal128 conversions do not raise `INEXACT_EXCEPTION`
- Build-time signal is whether both call-by-value/global-state and alternate macro configurations still compile.
