# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/struct_1.c

## Purpose
Regression-checks that forming an `svint8x2_t` compound literal from two single vectors is unsupported but does not crash the compiler.

## Important APIs/Data Structures
Key SVE/SME data types: `svint8_t`, `svint8x2_t`.
Local entry points: `f`.
Header surface: `arm_sve.h`.

## Control Flow
The function `f` contains only the tuple cast expression and no expected diagnostic. The success criterion is effectively “compile without ICE”.
Control flow is mostly linear inside the single test function: each call is an independent probe with no data dependence on previous probes beyond keeping representative values in scope.
There are no ACLE intrinsic calls to sequence here; the compiler front end or backend is being tested through ordinary C constructs, inline asm constraints, or macro-generated type checks instead.

## Dependencies
Compilation depends on `arm_sve.h` for ACLE declarations and typedefs.
DejaGnu options further constrain the environment: `-std=c99`.

## Integration Points
This is a front-end robustness test for tuple literal parsing and semantic rejection.

## Risks
Because the file is about compiler stability rather than a detailed semantic message, it can silently lose coverage if future changes start accepting the construct.

## Test/Build Signals
Explicit options: -std=c99.
