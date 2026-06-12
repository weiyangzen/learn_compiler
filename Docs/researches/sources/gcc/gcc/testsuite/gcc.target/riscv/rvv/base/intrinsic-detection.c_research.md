# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/base/intrinsic-detection.c

## Purpose
This preprocessor test verifies the macro contract exposed by the RISC-V intrinsic headers. It checks that generic ISA feature macros are not spuriously defined while the dedicated intrinsic-detection macros are.

## Important APIs/data structures
Primary RVV entry points: `__riscv_vector`, `__riscv_zvbb`, `__riscv_zve32f`, `__riscv_zve32x`, `__riscv_zve64d`, `__riscv_zve64f`, `__riscv_zve64x`, `__riscv_zvbc`, `__riscv_zvfbfmin`, `__riscv_zvfbfwma`, and 42 more.

## Control flow
The file executes entirely during preprocessing: a sequence of `#if`/`#error` checks turns missing or unexpected macro definitions into test failures.

## Dependencies
Headers: `<riscv_vector.h>`, `<sifive_vector.h>`, `<andes_vector.h>`. Build options pin the target configuration to `-march=rv64gc -mabi=lp64d`. The DejaGnu action is `preprocess`.

## Integration points
The source integrates with GCC's DejaGnu testsuite via `dg-do`, target-option, and `dg-final` directives, so its real consumer is the testsuite driver rather than production code. Its API surface is mediated through `riscv_vector.h`, which means the test simultaneously covers intrinsic header declarations and the backend expanders behind those builtins. These files integrate with the intrinsic header feature-gating layer and therefore act as a contract test for user-visible diagnostics and predefined macros.

## Risks
These tests guard user-facing contracts, so even harmless-looking macro or diagnostic wording changes can break them and should be treated deliberately.

## Test/build signals
Mode: `preprocess`. Command-line options: `-march=rv64gc -mabi=lp64d`.
