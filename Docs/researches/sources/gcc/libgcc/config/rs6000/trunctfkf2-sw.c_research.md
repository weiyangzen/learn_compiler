# Research: sources/gcc/libgcc/config/rs6000/trunctfkf2-sw.c

## Purpose
Implements software conversion from IBM long double format to IEEE binary128 on PowerPC targets that lack hardware IEEE 128-bit support.

## Important APIs/Data Structures
- Functions: __trunctfkf2_sw.
- Key macros/constants: __trunctfkf2_sw.
- Included headers: "soft-fp.h", "quad-float128.h".

## Control Flow
Entry logic is centered on `__trunctfkf2_sw`.

## Dependencies
- Direct headers: "soft-fp.h", "quad-float128.h".
- Relies on soft-fp support from `soft-fp.h` plus format-conversion macros from `quad-float128.h`.

## Integration Points
- Exposes libgcc/runtime entrypoints such as __trunctfkf2_sw for compiler-emitted calls or runtime startup hooks.

## Risks
- Floating-point support is sensitive to NaN payload rules, rounding-mode plumbing, and exception propagation, making cross-platform regressions subtle.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: covered by libgcc conversion and soft-fp regression tests that compare arithmetic/conversion results and exception behavior.
