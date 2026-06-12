# Chunk Research: chunk_794a6ce6300b_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 11195-13983

## Scope

This chunk is a data-only slice of the `du_int tests[][4]` initializer used by the ARM `__aeabi_uldivmod` unit test. Each row has the shape `{ dividend, divisor, expected_quotient, expected_remainder }` and supplies one unsigned 64-bit division case to the file-level test loop.

The range contains 2,789 table rows. It starts in the final high-divisor tail of the dividend `0x0747AE14078644FA`, then includes complete divisor sweeps for dividends from `0x0747AE140747AE14` through `0x8000000000000000`, and ends partway through the divisor sweep for dividend `0x8000000000000001`.

The visible complete dividend groups each use the same 143-value divisor set seen elsewhere in the generated table. The divisor set mixes small values (`1`, `2`, `3`, `0x10`), 32-bit boundary values (`0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFF`), nearby 64-bit carry-boundary values (`0x0000000100000000` and neighbors), pattern constants involving `0x0747AE14` and `0x078644FA`, signed-boundary-looking unsigned values around `0x7FFFFFFFFFFFFFFF` and `0x8000000000000000`, and high all-ones-adjacent divisors.

## APIs And Data Defined

- This chunk defines no functions, structs, macros, typedefs, or declarations.
- Its only API contribution is static test data in the file-scope `du_int tests[][4]` array declared earlier in the file.
- Each row contributes inputs and expected outputs for `test_aeabi_uldivmod(a, b, expected_q, expected_r)`, which later calls the runtime symbol `__aeabi_uldivmod`.
- The first column is the dividend. Visible dividend group starts are:
  `0x0747AE14078644FA` tail only,
  `0x0747AE140747AE14`,
  `0x0747AE147FFFFFFF`,
  `0x0747AE1480000000`,
  `0x0747AE14FFFFFFFD`,
  `0x0747AE14FFFFFFFE`,
  `0x0747AE14FFFFFFFF`,
  `0x7FFFFFFF00000000`,
  `0x7FFFFFFF00000001`,
  `0x7FFFFFFF00000002`,
  `0x7FFFFFFF00000003`,
  `0x7FFFFFFF00000010`,
  `0x7FFFFFFF078644FA`,
  `0x7FFFFFFF0747AE14`,
  `0x7FFFFFFF7FFFFFFF`,
  `0x7FFFFFFF80000000`,
  `0x7FFFFFFFFFFFFFFD`,
  `0x7FFFFFFFFFFFFFFE`,
  `0x7FFFFFFFFFFFFFFF`,
  `0x8000000000000000`,
  and partial coverage for `0x8000000000000001`.
- Expected quotients and remainders exercise both trivial and non-trivial cases: zero quotient when divisor exceeds dividend, exact division with zero remainder, quotient one near equality, and large quotients for small divisors.

## Control Flow

There is no executable control flow inside this chunk. Control flow is inherited from the surrounding file:

1. `main()` computes `N = sizeof(tests) / sizeof(tests[0])` on ARM targets.
2. It iterates over every row in `tests`.
3. For each row, it calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.
4. `test_aeabi_uldivmod` prepares ARM argument registers, branches to `__aeabi_uldivmod`, collects quotient and remainder from registers, compares them with this table's expected values, and returns nonzero on mismatch.
5. `main()` returns `1` on the first failing row; otherwise it returns `0`.

This chunk therefore affects runtime behavior only by adding rows to the iteration. A wrong expected value or malformed row would make the test fail even if the implementation is correct, while a missing row would reduce coverage for the corresponding operand pair.

## State And Data Effects

- The chunk creates compile-time initialized read-only-style test data; it performs no reads, writes, allocations, or I/O itself.
- Runtime state affected indirectly includes the local loop index in `main`, the local `q` and `r` variables in `test_aeabi_uldivmod`, and ARM call-clobbered registers used by the inline assembly harness.
- The rows intentionally cover unsigned division around 31-bit, 32-bit, 63-bit, and 64-bit boundary regions. Dividends near `0x7FFFFFFFFFFFFFFF` and `0x8000000000000000` are especially relevant to algorithms that split operands into high and low 32-bit halves.
- Divisors are never zero in this visible range. The file avoids relying on undefined or ABI-specific divide-by-zero behavior for these rows.
- Many rows have quotient `0` and remainder equal to the dividend, which validates the `divisor > dividend` path. Other rows have exact or near-exact quotients that validate remainder reconstruction.

## Dependencies

- The table element type `du_int` comes from `int_lib.h`, included near the top of the file.
- The surrounding declaration `du_int tests[][4]` and the enclosing `#if __arm__` block are outside this chunk but required for these rows to compile.
- `main()` and `test_aeabi_uldivmod` outside this chunk define how the four columns are interpreted.
- The test depends on the compiler-rt builtin symbol `__aeabi_uldivmod`, linked through the `%clang_builtins %s %librt` lit command at the top of the file.
- The inline assembly harness depends on ARM register conventions and on `_YUGA_BIG_ENDIAN` to select the correct word order for 64-bit values.
- The test is only meaningful on targets satisfying the lit requirement `arm-target-arch || armv6m-target-arch`; non-ARM compilation prints `skipped` and does not consume this table.

## Risks And Invariants

- Row ordering is not semantically required by `main()`, but the generated sweep pattern makes omissions and duplicate operand pairs easier to detect. Manual edits that disturb the pattern can hide coverage gaps.
- Every row must contain exactly four `du_int` constants in the expected column order: dividend, divisor, quotient, remainder. Swapping quotient and remainder would compile but fail at runtime.
- All constants use the `uLL` suffix. Removing it could change literal typing on some hosts or introduce warnings/errors in this compiler-rt test environment.
- Expected values must satisfy `dividend == divisor * expected_quotient + expected_remainder` and `expected_remainder < divisor` under unsigned 64-bit arithmetic. These are table invariants, not checked until the external builtin is executed.
- Boundary rows around `0x7FFFFFFFFFFFFFFF`, `0x8000000000000000`, `0xFFFFFFFF00000000`, and adjacent values are high-value coverage for carry, normalization, and high-word comparison bugs in 64-bit unsigned division.
- Because this chunk starts and ends inside the array initializer, it is not syntactically standalone. Chunk-local tooling must include neighboring lines to see the declaration, opening brace, closing brace, and conditional compilation structure.

## Unresolved Cross-Chunk References

- Lines before 11195 contain the start of `tests[][4]`, earlier dividend groups, and the first part of the `0x0747AE14078644FA` divisor sweep. This chunk begins with only that dividend's final 15 high-divisor rows.
- Lines after 13983 contain the remaining divisor rows for dividend `0x8000000000000001` and all later dividend groups through the end of the table.
- The function declaration and inline assembly implementation of `test_aeabi_uldivmod` are outside this chunk, so register-level ABI handling must be reviewed in earlier lines.
- The `main()` loop that consumes this table is outside this chunk near the end of the file.
- The actual `__aeabi_uldivmod` implementation is external to this test source, in compiler-rt runtime code selected by the build and target configuration.
