# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/poly-selftest-1.c

## Purpose
This self-test smoke case verifies that enabling `-fself-test` on an RVV-enabled target and a non-empty translation unit does not crash the compiler and either runs self-tests or emits the expected “not enabled” note.

## Important APIs and Data Structures
- The file has no independent runtime API; its effective interface is the translation unit plus DejaGnu directives.

## Control Flow
- Control flow is loop-driven, with 1 explicit `for`/`while` loop(s) used to stress repeated vector operations or optimizer behavior.

## Dependencies
- The file is self-contained and relies only on builtins or the default language environment; it does not include local helper headers.

## Integration Points
- Primary integration point: the GCC RISC-V RVV intrinsic front end, which must parse the source types and builtins under the `dg-options` target profile.

## Risks
- The main risk is silent behavior drift in intrinsic lowering or optimizer interaction, because these tests are small and rely on targeted patterns rather than broad end-to-end coverage.

## Test and Build Signals
- DejaGnu mode: `compile`.
- Target/build options: `-march=rv64gcv -mabi=lp64d -O0 -fself-test=$srcdir/selftests -mrvv-vector-bits=zvl -S`.
- Output is validated by regex: `^-fself-test: [0-9]+ pass\(es\) in [.0-9]+ seconds$|.*: note: self-tests are not enabled in this build$`.
