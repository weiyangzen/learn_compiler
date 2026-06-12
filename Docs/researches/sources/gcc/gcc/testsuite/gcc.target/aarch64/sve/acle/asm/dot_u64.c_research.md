# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/dot_u64.c

## Purpose
Verifies code generation for the non-lane dot-product ACLE intrinsics in `dot_u64.c`. It covers vector-vector accumulation and scalar/immediate broadcasts for svuint64_t from 16-bit unsigned inputs, making sure the compiler picks `udot` and the expected setup sequence.

## Important APIs/data structures
Exercises typed intrinsics such as `svdot_u64` and `svdot_n_u64`, plus overloaded `svdot`. Macro wrappers `TEST_DUAL_Z`, `TEST_DUAL_Z_REV`, and `TEST_DUAL_ZX` model vector destinations, reversed accumulator placement, and scalar input arguments of type `uint16_t`.

## Control flow
The file begins with tied accumulator cases, then reversed-operand forms that require a temporary destination, then an untied form that should materialize `movprfx`. It finishes with scalar-source tests from a live argument register and a literal immediate, both of which must be duplicated or moved into a vector lane before the final dot-product instruction.

## Dependencies
All files include `test_sve_acle.h`, which defines `INVOKE` and the `TEST_*` macro wrappers used to build callable test functions in both `TEST_FULL` and overload modes. The leading `dg-final` directive invokes `check-function-bodies` with `-DCHECK_ASM`, so the block comments become assembly regex expectations checked by the GCC testsuite harness. `TEST_DUAL_ZX` supplies the scalar parameter in the correct ABI position so the test can distinguish register-fed scalar broadcast lowering from immediate-fed lowering.

## Integration points
This file connects the ACLE front-end builtin surface to the AArch64 SVE backend’s dot-product expanders. It also covers the overloaded API path, so it guards both explicit-type names and generic overload resolution.

## Risks
Backend regressions can show up as the wrong `udot` variant, unnecessary copies around tied operands, or incorrect scalar materialization before the dot product. Since the checks are exact assembly regexes, changes in canonicalization or register naming can invalidate the expected pattern even when semantics remain correct.

## Test/build signals
Passing means the file compiles with SVE enabled and every annotated function body matches its expected regex under `check-function-bodies`. The source has no runtime assertions; the signal is purely compile-time assembly shape.
