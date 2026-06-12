# Research: sources/gcc/gcc/testsuite/c-c++-common/torture/builtin-arith-overflow-p-6.c

## Purpose
- Exercises runtime behavior under the GCC testsuite harness.
- The file targets arithmetic-overflow builtins across type combinations and constant/runtime forms.

## Important APIs/Data Structures
- Locally defined functions: `main`.
- Preprocessor macros: `OVFP`, `INT128_MAX`, `INT128_MIN`, `U`, `T`.

## Control Flow
- Local function flow summary: `main`: calls `TESTS`.

## Dependencies
- Local includes: `builtin-arith-overflow-1.h` (also listed).
- Target/harness gating appears via directives such as `dg-skip-if "" { ! run_expensive_tests`.

## Integration Points
- The file integrates with DejaGnu through directives including `dg-do run { target int128`; `dg-skip-if "" { ! run_expensive_tests`.

## Risks
- The file is target- or mode-sensitive; behavior can differ with ABI, PIE/PIC mode, available runtime support, or effective-target predicates.

## Test/Build Signals
- Declared test action: `run`.
- Environment gating: `dg-skip-if "" { ! run_expensive_tests`.
