# Research: sources/gcc/gcc/m2/mc-boot-ch/Glibm.c
## Purpose
This file exposes a selected set of libm routines through simple wrappers for GNU Modula-2 generated code.

## Important APIs/Data Structures
It exports typed wrappers for power, square root, arcsine, arctangent, two-argument arctangent, sine, cosine, tangent, floor, exponential, and logarithm across `float`, `double`, and `long double` variants. There are no custom data structures.

## Control Flow
Every function is a direct pass-through to the corresponding libm symbol such as `pow`, `powf`, `powl`, `sqrt`, `sin`, `logl`, and so on. There is no extra state or error translation.

## Dependencies
The file includes `config.h`, `system.h`, and `Glibm.h`, and depends entirely on host libm availability and the declarations that header provides.

## Integration Points
This is a leaf compatibility layer for higher-level Modula-2 numeric code. Its value is ABI stability rather than algorithmic behavior.

## Risks
Domain/range errors and floating-point exception behavior are passed through unchanged; callers must use `errno`, FP status flags, or higher-level checks themselves. The wrapper set is selective, so future callers may still need additional libm shims.

## Test/Build Signals
The build signal is simply that all selected libm entry points resolve on the host. There are no init hooks, assertions, or self-tests in this file.
