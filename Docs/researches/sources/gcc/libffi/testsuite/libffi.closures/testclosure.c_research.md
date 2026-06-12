# Research: sources/gcc/libffi/testsuite/libffi.closures/testclosure.c

## Purpose
Closure-only regression test that passes a four-float struct by value into generated closure code and verifies the callback observes the exact float members in order.

## Important APIs/Data Structures
- `cls_struct_combined`: four-float aggregate used as the sole by-value argument.
- `cls_struct_combined_fn`: prints and checks the incoming float members.
- `cls_struct_combined_gn`: closure adapter that copies the struct from `args[0]` and forwards it to the checking helper.

## Control Flow
1. Build an `ffi_type` descriptor for the four-float struct and prepare a one-argument void-return CIF.
2. Bind `cls_struct_combined_gn` to a closure.
3. Call the generated function pointer as `void (*)(cls_struct_combined)` and verify the printed field values.

## Dependencies
- Depends on `ffitest.h` and executable closure support from libffi.
- Relies on correct by-value passing of a pure-float small aggregate.
- Uses `fflush(stdout)` in the checker to keep output ordering deterministic under the testsuite.

## Integration Points
- Targets the closure half of libffi specifically; there is no direct `ffi_call` comparison in this file.
- Serves as a regression for PR 41908, where closure-side handling of such aggregates was problematic.
- Provides a minimal reproducer for pass-by-value float-aggregate callbacks.

## Risks
- Because only the closure path is tested, failures localize strongly to closure code generation or argument unmarshaling.
- Pure-float small structs often trigger backend special cases, so this simple file can catch nonobvious ABI regressions.
- The file does not return a value, so it covers argument handling but not aggregate-return logic.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "4 5 1 8" `.
- Includes: `ffitest.h`.
