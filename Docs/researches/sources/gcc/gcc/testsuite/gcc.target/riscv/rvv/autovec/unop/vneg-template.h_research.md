# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/unop/vneg-template.h

## Purpose
Defines the reusable integer and floating-point negation kernels used by the `vneg` test family.

## Important APIs/Data Structures
The key macro is `TEST_TYPE`, which emits `vneg_<TYPE>` functions for int8/int16/int32/int64, _Float16, float, and double.

## Control Flow
Each generated function runs a counted loop and stores the arithmetic negation of each source element into the destination array. All kernels are marked `noipa` to keep the loop shape visible to the vectorizer.

## Dependencies
Headers/includes: `stdint-gcc.h`.

## Integration Points
This header is shared between run tests and compile-only scan tests so both execution and code-generation paths exercise the same scalar source loop.

## Risks
The template assumes ordinary arithmetic negation semantics across integer and floating types. Overflow cases for the most negative signed integers are not singled out, so the tests focus on normal vectorization behavior rather than edge-case language semantics.

## Test/Build Signals
Test mode is `unspecified`. Scan/build signals: No explicit dg-final scan appears in the file.
