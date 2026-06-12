# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-check.h

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx512dq-check.h` is a small helper header for neighboring `GCC's i386 AVX-512 testsuite` cases. It sets feature macros and renames the entry hook that shared harness code will invoke.

## Important APIs/Data Structures
- Preprocessor macros that shape the test or harness: `AVX512DQ, avx512dq_test`.

## Control Flow
The header has no standalone execution flow. Its effect is indirect: consuming tests include it, pick up its feature macros, and let shared harness code call the renamed test entry.

## Dependencies
Included headers: `"avx512-check.h"`. Local testsuite helpers: `"avx512-check.h"`.

## Integration Points
The primary integration point is GCC's x86 frontend-to-backend path for AVX-512 builtins and intrinsics, especially how the i386 backend lowers them into specific EVEX instruction forms.

## Risks
These tests are sensitive to backend instruction selection and assembler pretty-printing, so legitimate refactors can break them without changing user-visible semantics.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- No `dg-final` directives are present; success is defined by clean compilation or by reaching the end of the runtime test without `abort()`.
