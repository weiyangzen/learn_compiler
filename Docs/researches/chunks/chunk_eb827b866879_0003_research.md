# Chunk Research: chunk_eb827b866879_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`
Line range: 5617-8405

## Scope

This chunk is a middle slice of the `tests[][4]` initializer for the ARM EABI unsigned 64-bit division/modulo test. It contains 2,789 table rows. Each row has the shape:

`{ dividend, divisor, expected_quotient, expected_remainder }`

The chunk does not define functions, macros, or types. Its behavior is data-driven through the surrounding file's ARM-only test harness.

## APIs And Data Contract

The visible API contract is the table row format consumed elsewhere by `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])`.

The chunk contributes constants to the global `du_int tests[][4]` array declared before this range. The first two fields are operands passed to `__aeabi_uldivmod`; the last two fields are the expected unsigned quotient and remainder. All literals are 64-bit unsigned constants using the `uLL` suffix.

No divisor-zero case is visible in this chunk. The first complete divisor subgrid starts at divisor `0x0000000000000001uLL`, preserving the division precondition.

## Operand Coverage

The chunk starts partway through the dividend block for `0x0000000300000002uLL`, covering only the final 16 high-end divisors from `0xFFFFFFFE80000000uLL` through `0xFFFFFFFFFFFFFFFFuLL`. Those entries all expect quotient zero and remainder equal to the dividend because every visible divisor is larger than the dividend.

It then contains full 143-row divisor sweeps for these dividends:

- `0x0000000300000003uLL`
- `0x0000000300000010uLL`
- `0x00000003078644FAuLL`
- `0x000000030747AE14uLL`
- `0x000000037FFFFFFFuLL`
- `0x0000000380000000uLL`
- `0x00000003FFFFFFFDuLL`
- `0x00000003FFFFFFFEuLL`
- `0x00000003FFFFFFFFuLL`
- `0x0000001000000000uLL`
- `0x0000001000000001uLL`
- `0x0000001000000002uLL`
- `0x0000001000000003uLL`
- `0x0000001000000010uLL`
- `0x00000010078644FAuLL`
- `0x000000100747AE14uLL`
- `0x000000107FFFFFFFuLL`
- `0x0000001080000000uLL`
- `0x00000010FFFFFFFDuLL`

For each full sweep, the divisor grid uses representative low/high 32-bit boundary values. The zero high word uses nonzero low words only: `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`. Nonzero high words use the same low-word set plus low zero, across high words such as `1`, `2`, `3`, `0x10`, `0x078644FA`, `0x0747AE14`, `0x7FFFFFFF`, `0x80000000`, `0xFFFFFFFD`, `0xFFFFFFFE`, and `0xFFFFFFFF`.

The chunk ends partway through the next dividend block, `0x00000010FFFFFFFEuLL`, covering the first 56 divisor cases from `0x0000000000000001uLL` through `0x0000001080000000uLL`.

## Control Flow

There is no local control flow in this slice. At runtime, the surrounding `main()` loop iterates over `tests`, calls the helper once per row, and fails immediately if a row produces a mismatched quotient or remainder.

Within this chunk, the effective flow is table order. The ordering groups rows by fixed dividend, then walks the divisor grid. This matters for diagnostics because the harness prints the failing operand pair, but does not print the table index.

## State

The only state contributed by this chunk is immutable test data in the `tests` global array. There are no mutable globals, local variables, heap allocations, or side effects here.

The expected values encode the invariant `dividend == divisor * expected_quotient + expected_remainder` with `expected_remainder < divisor`. Rows where the divisor exceeds the dividend consistently expect quotient `0` and remainder equal to the dividend.

## Dependencies

This data depends on declarations outside the chunk:

- `du_int` from `int_lib.h`.
- The `tests[][4]` declaration and surrounding braces.
- The ARM-only `#if __arm__` region.
- `test_aeabi_uldivmod`, which performs the inline assembly call to `__aeabi_uldivmod`.
- The file-level `main()` loop that consumes every row.

The expected results depend on standard unsigned 64-bit division semantics and on the ARM EABI helper returning quotient and remainder correctly through the value-in-registers convention handled by the surrounding helper.

## Risks

The largest local risk is transcription or generation drift in the table. Since the file is a large static initializer, a single wrong expected quotient or remainder will only be caught by running the test on an ARM target.

Chunk boundaries split logical dividend groups. This chunk begins in the final portion of the `0x0000000300000002uLL` sweep and ends before completing the `0x00000010FFFFFFFEuLL` sweep. Any merged report should avoid treating this chunk as a complete table section on its own.

The divisor grid is patterned but not programmatically generated in this file. Future edits could introduce missing, duplicated, or reordered cases without compiler diagnostics, as long as the initializer syntax remains valid.

## Unresolved Cross-Chunk References

The beginning of the `0x0000000300000002uLL` dividend sweep is in the previous chunk. The remainder of the `0x00000010FFFFFFFEuLL` dividend sweep is in the next chunk.

The array declaration, helper function, ABI comments, and `__aeabi_uldivmod` call mechanics are outside this line range. The closing array brace and `main()` loop are also outside this chunk. A final per-file report should merge those control-flow and ABI details with this chunk's table coverage.
