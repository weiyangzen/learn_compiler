# Chunk Research: chunk_228a8fe5eb3b_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 4476-8786

## Scope

This chunk is a middle slice of the PowerPC `__floatditf` test-vector header. The visible range is entirely inside the `tests[]` initializer for `struct testCase`, whose fields are `uint64_t input`, `double hi`, and `double lo` as declared earlier in the file.

The chunk contains 4,311 initializer entries. Each entry has the shape `{ INT64_C(<64-bit hex input>), <hex double hi>, 0x0p+0 }`. The first visible entry is line 4476, input `0x0000002200000802`, expected high double `0x1.100000401p+37`; the final visible entry is line 8786, input `0x0000100000408100`, expected high double `0x1.000004081p+44`.

## APIs And Data Defined

- No functions, macros, types, or standalone APIs are defined in this chunk.
- The chunk contributes data rows to the file-level `struct testCase tests[]` array declared before this range.
- Every visible row uses `INT64_C(...)` for the test input, even though the field type is `uint64_t`. In the harness, the value is passed to `__floatditf(int64_t)`, so two's-complement hex constants with high bits set represent negative `int64_t` cases after conversion.
- All visible expected low components are `0x0p+0`. This means these test cases expect the IBM double-double `long double` value to be represented entirely in the high `double` component for the covered integer range.
- The visible high-double exponents are distributed across `p+37`, `p+38`, `p+40`, `p+43`, and `p+44`. Counts in this chunk are: 122 entries at `p+37`, 998 at `p+38`, 1,036 at `p+40`, 1,892 at `p+43`, and 263 at `p+44`.
- There are 2,156 entries with positive high components and 2,155 entries with negative high components. The imbalance is expected from the requested line boundaries: the slice starts and ends on positive entries while most nearby data is organized in positive/negative companion rows.

## Control Flow

There is no local control flow. The chunk is static test data consumed by the PPC-specific `floatditf_test.c` harness.

The consuming flow is external to this range:

1. The harness includes the test-vector header and the `DD.h` double-double helper.
2. It iterates from `i = 0` to `numTests - 1`.
3. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
4. It computes `computed.ld = __floatditf(tests[i].input)`.
5. It compares the computed double-double high and low words against the expected row and fails on the first mismatch.

This chunk therefore affects execution only by adding expected input/output cases to that loop.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- At compile time it increases the static size of the `tests[]` array.
- At runtime the harness reads these rows sequentially; it does not mutate them.
- The expected state for every row is a zero low component and a precisely spelled hexadecimal high `double`. Any spelling or rounding change in a literal changes the expected bit pattern used by the equality comparison.
- Adjacent rows frequently pair a positive input with a negative input whose hex representation is the two's-complement counterpart near the same magnitude. The negative expected value is usually one least-step past the positive magnitude, reflecting signed integer conversion rather than unsigned interpretation.

## Dependencies

- The row type comes from the earlier `struct testCase` declaration in the same header.
- `INT64_C` depends on `<stdint.h>` being included by the harness before this header.
- Hex floating constants require a C compiler mode that supports C99-style hexadecimal floating literals.
- The data is consumed by `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c`, which declares `COMPILER_RT_ABI long double __floatditf(int64_t);`.
- The expected `long double` layout depends on the PPC test's `DD.h` union/helper, where an IBM double-double value is inspected as two `double` components.
- The test is PPC-specific and requires the PowerPC64 little-endian target condition from the harness.

## Risks And Invariants

- The largest risk is silent corruption of generated test data. A single changed digit in the integer literal or hex floating literal can make a valid `__floatditf` implementation fail, or let an incorrect implementation pass for that case.
- The `lo` field is uniformly zero in this chunk. Introducing a nonzero low component would change the intended class of cases and should be justified against the double-double conversion model.
- Because inputs are stored in a `uint64_t` field but passed to an `int64_t` parameter, preserving the exact 64-bit hex spelling matters for negative cases.
- The line range is not syntactically standalone. It starts and ends in the middle of the array initializer, so chunk-local parsing must include surrounding lines or wrap the fragment artificially.
- Equality comparison in the harness is exact on `double` components. The expected literals must preserve their precise hexadecimal form; decimal rewrites or formatter-driven changes would be risky.
- The visible data is ordered by increasing positive-magnitude clusters interleaved with signed negative companions. Reordering would probably not change harness semantics, but would make generated-data diffs and cross-chunk validation harder.

## Unresolved Cross-Chunk References

- The `struct testCase` declaration and opening `tests[]` initializer are before this chunk.
- The array continuation, closing brace, and `numTests` definition are after this chunk.
- The immediately preceding row at line 4475 is the negative companion for line 4474; this chunk begins at the next positive row, so the positive/negative grouping context crosses the lower boundary.
- The row at line 8787 is the negative companion for the final visible positive row at line 8786, so the final pair is split across the upper boundary.
- The actual implementation of `__floatditf`, the `DD` representation details, and the harness's full include setup are outside the requested source range.
