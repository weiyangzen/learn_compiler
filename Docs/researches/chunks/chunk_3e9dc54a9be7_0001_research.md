# Chunk Research: chunk_3e9dc54a9be7_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmodti4_test.c`
Line range: 1-1102

## Scope

This chunk is the opening slice of the compiler-rt unit test for the unsigned 128-bit division-with-remainder builtin `__udivmodti4`. It contains the lit test directives, includes, the `CRT_HAS_128BIT` feature guard, the local builtin prototype, the reusable test helper, a compile-time width assertion, and the beginning of a very large generated test-vector table.

The range is not a complete C translation unit by itself. The `tests` initializer opened here continues after line 1102, the `#ifdef CRT_HAS_128BIT` block closes much later, and the `main()` test driver is outside this chunk.

## APIs And Data Defined

- Lit metadata declares that the test is compiled with `%clang_builtins`, linked with `%librt`, and executed with `%run`; it requires both `librt_has_udivmodti4` and `int128`.
- The file includes `"int_lib.h"` for compiler-rt integer types, ABI decoration, endian-aware word unions, and 128-bit feature macros. It includes `<stdio.h>` for diagnostics.
- Under `#ifdef CRT_HAS_128BIT`, the chunk declares `COMPILER_RT_ABI tu_int __udivmodti4(tu_int a, tu_int b, tu_int* rem);`.
- `test__udivmodti4(tu_int a, tu_int b, tu_int expected_q, tu_int expected_r)` is the chunk's local test API. It calls `__udivmodti4`, compares both quotient and remainder, prints a detailed hexadecimal failure report, and returns nonzero on failure.
- `assumption_1` is a compile-time assertion shaped as a char array: `sizeof(ti_int) == 2*sizeof(di_int)`. It verifies the 128-bit signed integer type is twice the size of the 64-bit signed integer type.
- `tu_int tests[][4]` begins a four-column test table. Each row is `{dividend, divisor, expected_quotient, expected_remainder}`.
- Lines 47-1102 contain 1,056 complete table rows. Each 128-bit value is assembled from two 64-bit hexadecimal words using `(tu_int)HIGH << 64 | LOW`.

The visible rows cover generated boundary values rather than random data. Divisors are drawn from combinations of high and low words such as `0`, `1`, `0x80000000`, `0xFFFFFFFF`, `0x100000000`, `0x100000001`, `0x180000000`, `0x1FFFFFFFF`, `0x8000000000000000`, and all-ones variants, excluding a zero divisor. The visible dividend progression starts with `0`, then small 64-bit dividends, and reaches the start of the dividend `0x00000000000000000000000100000000` by the end of the chunk.

## Control Flow

The executable control flow visible in this chunk is limited to `test__udivmodti4`:

1. Allocate a local `tu_int r`.
2. Call `__udivmodti4(a, b, &r)`, storing the returned quotient in `q` and the out-parameter remainder in `r`.
3. If either `q` or `r` differs from its expected value, split all operands and results through `utwords` into high and low 64-bit halves and print a diagnostic.
4. Return `0` for success and `1` for mismatch via `!(q == expected_q && r == expected_r)`.

There is no loop over the table in this chunk. The visible table data becomes active only through the later `main()` function, which is outside the requested range.

## State And Data Effects

- `test__udivmodti4` mutates only local stack state: the remainder variable `r`, quotient variable `q`, and temporary `utwords` format helpers used on failure.
- The function passes the address of `r` to `__udivmodti4`, so the tested builtin is expected to write the remainder through a non-null `tu_int *`.
- On failure, the only external side effect in this chunk is writing a formatted diagnostic to standard output with `printf`.
- `tests` is a global array with static storage duration. It stores immutable test-vector data in practice, although it is not declared `const`.
- The table rows visible here intentionally avoid division by zero. The first row tests `0 / 1`, and subsequent rows keep the dividend zero while sweeping many nonzero divisors before moving to nonzero dividends.
- The expected values in this chunk are mostly quotient zero with remainder equal to the dividend whenever the dividend is smaller than the divisor. Visible early cases also include exact or simple divisions, such as dividend and divisor both equal to `1`, where quotient is `1` and remainder is `0`.

## Dependencies

- `sources/llvm-project/compiler-rt/lib/builtins/int_lib.h` provides `COMPILER_RT_ABI`, includes the integer type definitions, and also declares compiler-rt builtin helpers.
- `sources/llvm-project/compiler-rt/lib/builtins/int_types.h` defines `di_int`/`du_int` as 64-bit types, defines `ti_int`/`tu_int` when `CRT_HAS_128BIT` is available, and defines `utwords` for high/low access to an unsigned 128-bit integer.
- The actual implementation under test is `__udivmodti4` from compiler-rt's builtins library, linked through `%librt` by the lit RUN line.
- The test depends on Clang or a compatible compiler accepting `__attribute__((mode(TI)))`, 128-bit integer arithmetic, and the shift expression `(tu_int)high << 64`.
- The diagnostic formatting assumes `utwords.s.high` and `.low` are printable with `%llX`; this relies on the local compiler-rt typedefs mapping `du_int` to a type compatible with `unsigned long long` on the tested platform.

## Risks And Invariants

- The fundamental invariant is `a == q * b + r` with `0 <= r < b` for every nonzero divisor row. The test checks this indirectly by comparing against generated expected quotient and remainder columns.
- The builtin contract includes a nullable remainder pointer according to the comment, but this chunk only tests the non-null path because `test__udivmodti4` always passes `&r`.
- `tests` must remain a four-column array in the order `{a, b, expected_q, expected_r}`. Reordering columns would compile but invert the meaning of every row.
- Every literal expression must cast the high word to `tu_int` before shifting by 64. Removing that cast would make the shift invalid or undefined for a 64-bit left operand.
- The generated data is dense and repetitive, so manual edits are high risk: a single wrong expected quotient or remainder will look syntactically identical to surrounding rows and only surface as a runtime failure.
- The `CRT_HAS_128BIT` guard is required because `tu_int`, `ti_int`, and `utwords` do not exist when the target disables compiler-rt 128-bit support.
- The compile-time assertion only checks `ti_int` versus `di_int`; it does not directly assert `tu_int` size, though `tu_int` is defined from the same TI mode family.

## Unresolved Cross-Chunk References

- The `tests` array continues after line 1102. This chunk ends in the middle of the row stream, with the next divisor cases for the dividend `0x00000000000000000000000100000000` outside the requested range.
- The closing `};` for `tests`, the closing `#endif` for `CRT_HAS_128BIT`, and `main()` are outside this chunk.
- The later `main()` function determines how many table rows are executed and how `test__udivmodti4` return values affect process exit status.
- Other chunks contain the remaining dividend/divisor combinations, including larger high-word dividends and high-word divisors needed to fully characterize coverage of 128-bit division paths.
- The implementation of `__udivmodti4` is outside this test file, so algorithm-specific branches, normalization behavior, and remainder-pointer null handling cannot be verified from this chunk alone.
