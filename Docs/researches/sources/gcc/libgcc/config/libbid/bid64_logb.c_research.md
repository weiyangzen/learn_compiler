# Research: sources/gcc/libgcc/config/libbid/bid64_logb.c

## Purpose
This file implements `bid64_logb`, which returns the unbiased decimal exponent of a BID64 operand adjusted by the number of coefficient digits, matching the IEEE 754 `logb`-style operation for decimal data.

## Important APIs/Data Structures
- `bid64_logb(UINT64 x, ...)`: sole exported routine in the file.
- `unpack_BID64`: used to classify the operand and recover sign, exponent, and coefficient.
- `int_double dx`: helper union used to derive an approximate binary exponent from the coefficient.
- Shared tables: `estimate_decimal_digits` and `power10_table_128`.

## Control Flow
The function unpacks the BID64 operand and treats any non-finite classification from `unpack_BID64` as invalid, returning `0x80000000` and raising `INVALID_EXCEPTION` when status flags are enabled. For finite values, it derives the number of decimal digits in the coefficient. A 16-digit coefficient is handled by a fixed shortcut; smaller coefficients use an exact conversion to `double`, a binary-exponent lookup into `estimate_decimal_digits`, and a threshold compare against `power10_table_128` to correct the digit count if needed.

Once the digit count is known, the file computes `exponent_x - DECIMAL_EXPONENT_BIAS + digits - 1` and returns that integer.

## Dependencies
- `bid_internal.h` for unpacking, status flags, unions, and shared tables.
- No other source-local helpers or secondary includes are required.

## Integration Points
`bid64_logb` is a small utility entry point that can be used by higher-level decimal math routines or classification helpers that need the adjusted exponent of a BID64 value. It shares the same unpacking and digit-estimation infrastructure as the larger arithmetic files, so it stays consistent with their interpretation of coefficient length.

## Risks
- The function treats all non-finite results from `unpack_BID64` the same way, so behavior for zero depends on how `unpack_BID64` classifies zero in this library.
- Digit estimation relies on the shared threshold tables; corruption there would surface here as off-by-one exponents.
- The invalid-return sentinel is hard-coded, so ABI consumers must already know that convention.

## Test/Build Signals
- This is a compact translation unit with a single include, so build integration is low-risk.
- Tests should verify finite values around powers of ten, maximum 16-digit coefficients, and special operands that are expected to raise invalid.
- Because the return type is `int` rather than BID64, tests should validate the integer result and status flags together.
