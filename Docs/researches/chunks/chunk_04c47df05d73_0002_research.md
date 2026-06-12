# Chunk Research: chunk_04c47df05d73_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/arm/aeabi_uldivmod_test.c`  
Line range: 2828-5616

## Scope

This chunk is a contiguous slice of the large `du_int tests[][4]` initializer used by the ARM EABI unsigned 64-bit divide/modulo unit test. It contains 2,789 table rows. Each row has the shape:

`{ dividend, divisor, expected_quotient, expected_remainder }`

There are no function definitions, declarations, preprocessor directives, loops, branches, or local comments inside this line range. The chunk contributes expected-output data consumed by the test harness outside the chunk.

## APIs And Exports

This chunk does not define a standalone API. Its only exported surface is data inside the file-scope `tests` array declared earlier as `du_int tests[][4]`.

The row contract is inherited from the surrounding file:

- Column 0 is the unsigned 64-bit dividend passed as `a`.
- Column 1 is the unsigned 64-bit divisor passed as `b`.
- Column 2 is the expected quotient from `a / b`.
- Column 3 is the expected remainder from `a % b`.

The table values are written as `uLL` hexadecimal constants so they can initialize `du_int` values precisely across 32-bit ARM test builds.

## Data Coverage

The chunk begins in the middle of the dividend group for `0x000000017FFFFFFF` and ends in the middle of the dividend group for `0x0000000300000002`.

Dividend groups visible in this chunk:

- Partial group: `0x000000017FFFFFFF`, from divisor `0x0000001080000000` through `0xFFFFFFFFFFFFFFFF`.
- Full groups: `0x0000000180000000`, `0x00000001FFFFFFFD`, `0x00000001FFFFFFFE`, `0x00000001FFFFFFFF`, `0x0000000200000000`, `0x0000000200000001`, `0x0000000200000002`, `0x0000000200000003`, `0x0000000200000010`, `0x00000002078644FA`, `0x000000020747AE14`, `0x000000027FFFFFFF`, `0x0000000280000000`, `0x00000002FFFFFFFD`, `0x00000002FFFFFFFE`, `0x00000002FFFFFFFF`, `0x0000000300000000`, and `0x0000000300000001`.
- Partial group: `0x0000000300000002`, from divisor `0x0000000000000001` through `0xFFFFFFFE7FFFFFFF`.

The divisors follow the surrounding generated grid of boundary-heavy values: tiny divisors, powers and near-powers of two, 32-bit boundary values, mixed high/low-word constants such as `0x078644FA...` and `0x0747AE14...`, signed-boundary-looking values such as `0x7FFFFFFF...` and `0x80000000...`, and all-ones/near-all-ones high-word cases. The expected results cover both nonzero quotient cases when `dividend >= divisor` and quotient-zero cases when the divisor exceeds the dividend.

## Control Flow

There is no control flow in this chunk. At runtime, rows from this range are reached only by the `main()` loop outside the chunk, which computes `N = sizeof(tests) / sizeof(tests[0])` and calls `test_aeabi_uldivmod(tests[i][0], tests[i][1], tests[i][2], tests[i][3])` for every row.

The only effective ordering is data ordering. The file relies on the rows being inside the `tests` initializer and separated by commas. No row in this chunk names another row, and no row changes test behavior except by adding one more case to the global table.

## State And Dependencies

State represented here is expected arithmetic truth data for the `__aeabi_uldivmod` test. The chunk depends on context outside the range for:

- The `du_int` type from `int_lib.h`.
- The `tests[][4]` declaration opened before line 2828.
- The `#if __arm__` conditional that includes this data only for ARM builds.
- The `test_aeabi_uldivmod` helper that performs inline-assembly calls to `__aeabi_uldivmod` and compares the returned quotient and remainder.
- The `main()` loop near the end of the file that iterates through every row.

The data has no mutable state. The test executable reads the rows and returns failure when any actual quotient/remainder pair differs from the expected pair.

## Risks And Fragility

- The chunk is generated-looking, dense, and repetitive. A single wrong literal can create a false failure or hide a real ABI/runtime divide bug.
- Because this range starts and ends mid-table, syntax depends on neighboring chunks preserving commas, braces, the opening `tests` declaration, and the final array terminator.
- Values around `0x00000001FFFFFFFF`, `0x0000000200000000`, `0x00000002FFFFFFFF`, and `0x0000000300000000` are important 32-bit word-boundary cases for a 64-bit division routine on 32-bit ARM. Off-by-one mistakes in expected quotient/remainder literals are especially plausible here.
- Many rows intentionally have quotient `0` and remainder equal to the dividend because the divisor is larger than the dividend. Mechanical edits that normalize or compress these rows could accidentally remove useful divisor-boundary coverage.
- The divisor list includes no zero divisor in this chunk; adding one would introduce undefined/trapping divide behavior rather than another ordinary expected-output case.
- The harness uses ARM register-return ABI details outside this chunk. These table rows cannot validate the ABI path unless the surrounding inline assembly and `__aeabi_uldivmod` declaration remain correct.

## Unresolved Cross-Chunk References

- The chunk starts at line 2828 after earlier rows for the same dividend `0x000000017FFFFFFF`; the beginning of that dividend's divisor sweep is in the previous chunk.
- The chunk ends at line 5616 before the remaining divisors for dividend `0x0000000300000002`; subsequent rows are in the next chunk.
- The declaration of `tests`, the meaning of each column, and the `__arm__` guard are outside this line range.
- The execution path through `main()` and `test_aeabi_uldivmod()` is outside this chunk and must be covered by neighboring chunk reports or the final per-file merge.
- The source comments say the test is based on `udivmoddi4_test.c`, but the corresponding generator or source table is not visible in this chunk.
