# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/complex-sign-mixed-sub.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets complex arithmetic edge cases involving signed zero propagation.

## Important APIs/Data Structures
- Locally defined functions: `check_sub_float`, `check_sub_double`, `check_sub_long_double`, `main`.
- Preprocessor macros: `CHECK_SUB`.
- Compiler builtins exercised directly: `__builtin_copysignf`, `__builtin_copysign`, `__builtin_copysignl`.

## Control Flow
- Local function flow summary: `check_sub_float`: calls `CHECK_SUB`. `check_sub_double`: calls `CHECK_SUB`. `check_sub_long_double`: calls `CHECK_SUB`. `main`: terminates via `exit`; calls `check_sub_float`, `check_sub_double`, `check_sub_long_double`.

## Dependencies
- Local includes: `complex-sign.h` (also listed).
- Target/harness gating appears via directives such as `dg-skip-if "double support is incomplete" { "avr-*-*"`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run`; `dg-options "-std=gnu99" { target c`; `dg-skip-if "double support is incomplete" { "avr-*-*"`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `run`.
- Option signals: `dg-options "-std=gnu99" { target c`.
- Environment gating: `dg-skip-if "double support is incomplete" { "avr-*-*"`.
