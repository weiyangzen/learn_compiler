# Chunk Research: chunk_04fefb8ca58b_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 1-2827

## Scope

This chunk is the opening slice of an ARM-only compiler-rt unit test for the unsigned 64-bit ARM EABI helper `__aeabi_uldivmod`. It contains the lit requirements and run line, includes `int_lib.h` and `<stdio.h>`, enters the `#if __arm__` guarded body, defines the assembly-based test helper, establishes one compile-time integer-width assumption, and begins a very large table of precomputed division cases.

The requested range is not a complete C translation unit. It starts the global `tests[][4]` initializer at line 54 and ends in the middle of that initializer at line 2827. The `main()` loop, the end of the table, and the closing preprocessor conditionals are outside this chunk.

## APIs And Data Defined

- Lit test metadata:
  - `// REQUIRES: arm-target-arch || armv6m-target-arch` restricts the test to ARM-capable test configurations.
  - `// RUN: %clang_builtins %s %librt -o %t && %run %t` compiles this file with compiler-rt builtins and executes the produced binary.
- External builtin declaration:
  - `COMPILER_RT_ABI void /* __value_in_regs */ __aeabi_uldivmod(du_int a, du_int b);`
  - The declaration is intentionally written as `void` because the test calls the helper through inline assembly and reads the ABI return registers directly.
- Test helper:
  - `int test_aeabi_uldivmod(du_int a, du_int b, du_int expected_q, du_int expected_r)` calls `__aeabi_uldivmod`, captures quotient and remainder from ARM registers, prints a diagnostic on mismatch, and returns nonzero on failure.
- Compile-time assumption:
  - `char assumption_1[sizeof(di_int) == 2*sizeof(si_int)] = {0};` requires the `int_lib.h` signed double-integer type to be exactly two signed single-integer words. This supports the `%Q`/`%R` register-half assumptions in the inline assembly.
- Test data:
  - `du_int tests[][4]` starts a table whose rows are `{ dividend, divisor, expected_quotient, expected_remainder }`.
  - Lines 56-2827 contain 2,772 visible rows.
  - Each complete dividend block uses 143 nonzero divisor values. The chunk contains complete blocks for dividends from `0x0000000000000000` through `0x000000010747AE14`, then the first 55 rows for dividend `0x000000017FFFFFFF`.
  - The visible divisor set emphasizes small values, word-boundary values, 32-bit maximum-adjacent values, composed high/low-word values, and 64-bit maximum-adjacent values. Examples include `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`, `0x0000000100000000`, `0x8000000000000000`, and `0xFFFFFFFFFFFFFFFF`.

## Control Flow

The executable control flow visible in this chunk is contained in `test_aeabi_uldivmod`:

1. Local `du_int q, r` variables are declared for the observed quotient and remainder.
2. Inline ARM assembly moves the low and high halves of `a` and `b` into the EABI argument registers.
3. The assembly branches to `__aeabi_uldivmod`.
4. The helper copies return registers back into `q` and `r`.
5. The C code compares the observed results with the expected quotient and remainder.
6. On mismatch, `printf` emits the dividend, divisor, observed quotient, observed remainder, expected quotient, and expected remainder in hexadecimal.
7. The function returns `0` for pass and `1` for failure.

The register moves are conditional on `_YUGA_BIG_ENDIAN`. In little-endian mode the dividend is passed as low half in `r0` and high half in `r1`, while the divisor is passed as low half in `r2` and high half in `r3`; quotient and remainder are read back in the same low/high order from `r0:r1` and `r2:r3`. In big-endian mode the high/low register ordering is reversed for both inputs and outputs.

The table itself has no direct control flow in this chunk. Its rows are consumed by the later `main()` loop outside the requested range.

## State And Data Effects

- The chunk defines global read-only-by-convention test data in `tests`, although it is not declared `const`.
- `test_aeabi_uldivmod` mutates only local variables `q` and `r`.
- The inline assembly clobbers `lr`, `r0`, `r1`, `r2`, and `r3` and calls into the runtime builtin.
- On failure, the helper writes to standard output through `printf`.
- There is no heap allocation, file I/O, persistent state, or mutation of the `tests` table in the visible range.

## Dependencies

- `int_lib.h` supplies compiler-rt integer typedefs such as `du_int`, `di_int`, and `si_int`, plus ABI macros such as `COMPILER_RT_ABI`.
- `<stdio.h>` supplies `printf`.
- The file depends on an ARM compiler accepting GNU-style extended inline assembly, `%Q`/`%R` operand modifiers for integer halves, and ARM register names `r0`-`r3` and `lr`.
- `_YUGA_BIG_ENDIAN` controls register-half ordering for big-endian targets.
- The linked compiler-rt builtins library must provide `__aeabi_uldivmod`.
- The lit substitutions `%clang_builtins`, `%librt`, and `%run` come from the compiler-rt test infrastructure.
- The unshown `main()` below this chunk is required to iterate over `tests` and aggregate failures.

## Risks And Invariants

- The core ABI invariant is that `__aeabi_uldivmod` returns a two-field value-in-registers result: quotient in `r0:r1` and remainder in `r2:r3`, with word order adjusted for endianness. Any mismatch between the assembly and the target ABI will produce false failures.
- The declaration intentionally does not model the returned struct in C. Calling the helper normally or changing the declaration without preserving the register capture would alter the purpose of this test.
- The inline assembly has a narrow target contract. It is guarded by `#if __arm__`; compiling it for non-ARM targets would fail or be meaningless.
- The table avoids division by zero in the visible rows. Introducing a zero divisor would make expected behavior undefined for this runtime helper test.
- Expected values must satisfy unsigned 64-bit division semantics: `dividend == divisor * expected_quotient + expected_remainder` and `expected_remainder < divisor`.
- The global data is large and generated-looking. Manual row edits risk subtle expected-value mistakes that may only fail on specific ARM configurations.
- The range boundary is mid-initializer and mid-dividend block. Chunk-local syntax checks or table completeness checks will fail unless they account for the continuation after line 2827.
- The `printf` format uses `%llX` with `du_int` values. This relies on `du_int` being compatible with `unsigned long long` on the tested compiler-rt configuration.

## Unresolved Cross-Chunk References

- The remainder of `tests[][4]` after line 2827 is outside this chunk, including the rest of the `0x000000017FFFFFFF` dividend block and many later dividend blocks.
- The closing brace and semicolon for `tests`, the `#endif` closing `#if __arm__`, `main()`, and the final non-ARM handling are outside this range.
- The actual implementation of `__aeabi_uldivmod` is linked from compiler-rt builtins and is not visible here.
- The source test named in the comment, `udivmoddi4_test.c`, is outside this chunk; it likely explains the generated-case pattern but is not needed to understand the visible harness.
- The definitions of `du_int`, `di_int`, `si_int`, `COMPILER_RT_ABI`, and `_YUGA_BIG_ENDIAN` are external to this file.
