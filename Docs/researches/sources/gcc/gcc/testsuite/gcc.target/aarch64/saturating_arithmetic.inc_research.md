# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/saturating_arithmetic.inc

## Purpose
- include-template coverage for `saturating_arithmetic.inc` used by AArch64 target tests; the source comment describes it as template file for scalar saturating arithmetic validation. This file defines scalar saturating addition and subtraction functions for a given type. This type, along with the corresponding minimum and maximum values for that type, must be defined by any test.... It centers on top-level functions `uadd`, `uadd2`, `usub`; key operations through `__builtin_add_overflow`.

## Important APIs/Data Structures
- Defined entry points: `uadd`, `uadd2`, `usub`
- Compiler builtins or ACLE intrinsics under test: `__builtin_add_overflow`
- Macro-level contract: `#define SAT_ARIT_INC`; `#define UT unsigned int`; `#define UMAX UINT_MAX`; `#define UMIN 0`

## Control Flow
- This include template contributes reusable helper functions to whichever test source defines the expected type macros before inclusion.
- Function flow is mostly straight-line with 1 conditional branch; test success is determined by compile results or emitted code shape rather than rich runtime state.
- The functions are intentionally independent, so each one isolates a separate pattern, operand shape, or ABI transition for the backend to lower.

## Dependencies
- Direct includes: `limits.h`

## Integration Points
- Integrated with the GCC DejaGnu testsuite through in-file `dg-*` directives that decide whether the file is compiled, run, skipped, or inspected post-build.
- Touches GCC internal builtin expansion through `__builtin_add_overflow`.

## Risks
- Builtin-focused cases are sensitive to optimization level and middle-end canonicalization, because different but equivalent trees may avoid the expected expansion path.

## Test/Build Signals
- This file is not a standalone runnable test; build signals come from consumers that include it under the testsuite harness.
