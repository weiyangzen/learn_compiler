# Research: sources/gcc/libffi/testsuite/libffi.closures/problem1.c

## Purpose
Regression-style struct-return test that sums two three-double structs, first through `ffi_call` and then through a closure, to ensure a medium-sized floating-point aggregate is passed and returned consistently.

## Important APIs/Data Structures
- `my_ffi_struct`: three-double aggregate used for both parameters and return value.
- `callee`: native implementation that sums matching fields.
- `stub`: closure adapter that reconstructs two by-value structs from `args` and stores the summed aggregate in `resp`.

## Control Flow
1. Describe `my_ffi_struct` with three `ffi_type_double` elements and prepare a two-argument CIF that also returns the same struct type.
2. Invoke `callee` through `ffi_call`, print the intermediate and final values, and verify the returned fields.
3. Bind `stub` to a closure and call the generated entry point as a native function with the same two structs.

## Dependencies
- Depends on `ffitest.h` and the standard libffi closure APIs.
- Uses a single struct descriptor for both arguments and return value, which is common in foreign-function bindings.
- Relies on correct handling of by-value double aggregates in both directions.

## Integration Points
- Acts as a compact regression for struct-return logic, especially on targets with special aggregate-return conventions.
- Uses printed `res:` output in addition to `CHECK`s, which helps distinguish call-side and closure-side failures.
- Shows the minimum closure adapter shape needed to forward a struct-returning function.

## Risks
- If the struct-return convention differs between caller and closure code, one half of the test can fail while the other still prints plausible values.
- The test assumes the three-double C layout is contiguous and matches the `ffi_type` descriptor exactly.
- Because the arithmetic is simple, incorrect field ordering is the most likely failure mode.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "1 2 3 1 2 3: 2 4 6" `.
- Contains DejaGNU directive `dg-output "\nres: 2 4 6" `.
- Contains DejaGNU directive `dg-output "\n1 2 3 1 2 3: 2 4 6" `.
- Contains DejaGNU directive `dg-output "\nres: 2 4 6" `.
- Includes: `ffitest.h`.
