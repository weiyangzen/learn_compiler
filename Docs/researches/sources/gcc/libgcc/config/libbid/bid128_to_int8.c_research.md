# Research: sources/gcc/libgcc/config/libbid/bid128_to_int8.c

## Purpose

This file defines the BID128 to signed 8-bit conversion entry points as thin macro-generated wrappers. Rather than implementing decimal parsing and rounding locally, it specializes a common “small signed integer” conversion template around the existing BID128 to int32 converters.

## Important APIs/Data Structures

- `bid128_to_int8_rnint`
- `bid128_to_int8_xrnint`
- `bid128_to_int8_rninta`
- `bid128_to_int8_xrninta`
- `bid128_to_int8_int`
- `bid128_to_int8_xint`
- `bid128_to_int8_floor`
- `bid128_to_int8_ceil`
- `bid128_to_int8_xfloor`
- `bid128_to_int8_xceil`

The file itself exposes two important constants:

- `SIZE_MASK` = `0xffffff80`
- `INVALID_RESULT` = `0x80`

It also depends on the macro `BID_TO_SMALL_INT_CVT_FUNCTION`, which takes the result type, exported function name, source type, delegated wider conversion function, wider intermediate type, size mask, and invalid sentinel.

## Control Flow

There is no handwritten control flow in this file; all ten functions are emitted by repeated macro instantiation. Based on the macro arguments visible here, the generated wrappers follow a consistent pattern:

- call the corresponding BID128-to-int32 conversion routine for the requested rounding mode,
- inspect the widened `int` result against `SIZE_MASK` to detect whether any bits outside the signed 8-bit range are set,
- return `INVALID_RESULT` when the narrowed value is out of range,
- otherwise cast or narrow the result to `char`.

The paired naming strongly suggests that each int8 routine inherits the rounding behavior of its int32 delegate:

- nearest-mode int8 wrappers delegate to `bid128_to_int32_rnint` or `bid128_to_int32_rninta`,
- directed and truncation wrappers delegate to the matching int32 variant,
- `x*` wrappers delegate to the `x*` int32 variants so any inexact-flag side effects originate in the wider converter.

Because the macro body is not in this file, the narrowing details are inferred from the instantiation parameters rather than observed directly.

## Dependencies

- `bid_internal.h` is the only direct include.
- Every exported function in this file depends on a corresponding `bid128_to_int32_*` conversion routine named in the macro calls.
- The small-conversion wrapper logic itself is supplied by `BID_TO_SMALL_INT_CVT_FUNCTION`, not by handwritten code in this source file.

## Integration Points

- This file bridges the full BID128 conversion machinery to native 8-bit signed results.
- It is tightly coupled to `bid128_to_int32.c`, because every int8 entry point reuses an int32 conversion function for its actual decimal-to-integer semantics.
- The shared macro likely makes this file part of a broader pattern used for other narrow integer widths in libbid.

## Risks

- Correctness depends almost entirely on the macro contract and on the int32 delegate behavior. A bug in either place affects all ten int8 entry points at once.
- `char` signedness is implementation-defined in C, so using `char` as the public result type makes the wrapper sensitive to how libbid expects host compilers to treat 8-bit signed results.
- The overflow screen relies on `SIZE_MASK` and `INVALID_RESULT` matching the delegate’s result representation exactly.

## Test/Build Signals

- The file is only 67 lines long and contains no handwritten arithmetic, which is a strong signal that tests should focus on wrapper behavior rather than duplicate the full BID128 conversion matrix.
- Good tests are:
  - successful narrowing at `-128`, `-1`, `0`, `127`,
  - overflow or underflow just outside the int8 range,
  - consistency between each int8 function and its int32 delegate for the same rounding mode,
  - propagation of inexact signaling through the `x*` variants.
