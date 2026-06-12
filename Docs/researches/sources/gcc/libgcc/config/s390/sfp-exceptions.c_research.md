# Research: sources/gcc/libgcc/config/s390/sfp-exceptions.c

## Purpose
Materializes floating-point exceptions for S/390 soft-fp operations by executing carefully chosen hardware expressions that raise the requested IEEE exception classes.

## Important APIs/Data Structures
- Functions: __sfp_handle_exceptions.
- Key macros/constants: __math_force_eval_div.
- Included headers: "sfp-machine.h".

## Control Flow
The single entrypoint checks each bit in `_fex` and deliberately evaluates a representative floating-point operation (invalid, divide-by-zero, overflow, underflow, inexact) so hardware raises the same exception class that soft-fp reported.

## Dependencies
- Direct headers: "sfp-machine.h".
- Depends on exception bit definitions and rounding setup from `sfp-machine.h`.

## Integration Points
- Exposes libgcc/runtime entrypoints such as __sfp_handle_exceptions for compiler-emitted calls or runtime startup hooks.

## Risks
- Floating-point support is sensitive to NaN payload rules, rounding-mode plumbing, and exception propagation, making cross-platform regressions subtle.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
