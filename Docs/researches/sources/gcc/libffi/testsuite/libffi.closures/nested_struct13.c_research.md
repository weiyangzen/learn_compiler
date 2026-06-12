# Research: sources/gcc/libffi/testsuite/libffi.closures/nested_struct13.c

## Purpose
Validates passing and returning a float-prefixed struct that itself contains another float pair, a layout added in 2021 to exercise modern small-float aggregate handling in both `ffi_call` and closure mode.

## Important APIs/Data Structures
- `A`: two-float leaf struct.
- `B`: outer struct with leading float `x` plus nested `A y`.
- `B_fn`/`B_gn`: native and closure implementations that add a scalar float argument to every float member of `B`.

## Control Flow
1. Describe `A` and `B` with nested `ffi_type` arrays.
2. Call `B_fn` through `ffi_call`, then verify each float component of the returned `B`.
3. Install `B_gn` as a closure and invoke the generated entry point to confirm the same field-wise behavior.

## Dependencies
- Depends on `ffitest.h` for float equality checks and closure setup.
- Relies on correct by-value handling for compact float aggregates.
- Uses a simple arithmetic kernel so that any failure is more likely ABI-related than algorithmic.

## Integration Points
- Extends the older nested-struct family with a newer pure-float layout.
- Covers both libffi caller code and closure-generated callee code.
- Provides a compact regression for targets that classify small float structs differently from mixed scalar structs.

## Risks
- Pure-float aggregates often have special calling rules, so backend drift can affect this file even if integer-heavy nested tests still pass.
- Closure and direct-call code must agree on nested float layout and return classification.
- The test is small enough that a backend may appear to work until register allocation boundaries change; this file helps pin that down.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "12.125 24.75 31.625 32.25: 36.875 43.75 44.375" `.
- Contains DejaGNU directive `dg-output "\n12.125 24.75 31.625 32.25: 36.875 43.75 44.375" `.
- Includes: `ffitest.h`.
