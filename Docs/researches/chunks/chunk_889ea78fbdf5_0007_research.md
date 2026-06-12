# Chunk Research: chunk_889ea78fbdf5_0007

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 25604-29802

## Scope

This chunk is a middle slice of a large static test-vector header for PowerPC `long double` conversion testing. It contains only entries in `struct testCase tests[]`; no declarations, helper functions, preprocessor conditionals, or array boundaries are inside the requested range.

The visible entries map signed 64-bit integer bit patterns to an expected double-double representation split into `hi` and `lo` `double` fields. The chunk starts at input `INT64_C(0x0200000400204000)` and ends at `INT64_C(0x1000088000000080)`, with the surrounding file continuing both before and after this range.

## APIs And Data Defined

- The chunk contributes 4,199 initializer rows to the file-level `struct testCase tests[]` array declared earlier in the header.
- Each row has the same tuple shape: `{ INT64_C(input), hi, lo }`, where `input` is stored in the `uint64_t input` field even though `__floatditf` consumes it as an `int64_t` in the visible test driver.
- The expected result is encoded as two hexadecimal floating literals. `hi` is the leading double of the expected IBM/double-double `long double` value; `lo` is the low correction term.
- The rows in this chunk cover positive and negative two's-complement input patterns. Positive examples begin with `0x0200...` through `0x1000...`; paired negative examples commonly use complementary high patterns such as `0xfdff...` or `0xefff...`.
- The expected `hi` exponents visible in this slice are concentrated at `p+57` and `p+60`. The chunk includes 2,532 rows whose expected representation uses `p+57` and 1,667 rows using `p+60`.
- `lo` is often zero, but many rows intentionally exercise non-zero low terms such as `0x1p+1`, `0x1p+7`, `-0x1.8p+1`, and `0x1.fcp+6`, which are important for exact double-double rounding checks.

## Control Flow

There is no local runtime control flow in this chunk. Its control-flow role is data-driven:

1. A C test driver iterates from `i = 0` to `numTests - 1`.
2. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
3. It computes `computed.ld = __floatditf(tests[i].input)`.
4. It compares the computed double-double halves against the row's expected `hi` and `lo` values and fails on the first mismatch.

The row ordering is therefore semantically relevant for diagnostics and coverage organization, even though individual entries are independent test cases.

## State And Side Effects

- This chunk defines immutable test data only. It does not mutate global state, perform I/O, allocate memory, or call any API.
- Runtime side effects are external to the chunk and occur only when the test driver consumes the table: calls to `__floatditf`, reads from `tests[]`, writes to local `DD` union variables, and diagnostic `printf` calls on mismatch.
- The chunk increases the size of the static `tests[]` object and therefore influences `numTests`, which is computed near the end of the header as `sizeof(tests) / sizeof(struct testCase)`.

## Dependencies

- Depends on the file-level `struct testCase` definition visible at the start of `floatditf_test.h`: `uint64_t input; double hi; double lo;`.
- Depends on `<stdint.h>` or equivalent definitions for `uint64_t` and `INT64_C`; in the visible PPC test driver, `<stdint.h>` is included before the test-vector header is expected to be included.
- Depends on C hexadecimal floating-literal support for exact `double` constants.
- Depends on the PPC/compiler-rt test convention that `long double` is represented and inspected through `DD`, whose `hi` and `lo` fields expose the double-double halves.
- Runtime validation depends on `COMPILER_RT_ABI long double __floatditf(int64_t)` from compiler-rt builtins and on the LIT requirement `target-is-powerpc64le` in the visible test source.

## Risks And Invariants

- Numeric fidelity is the main invariant. Any change to an input literal, `hi`, or `lo` can silently alter exact-conversion coverage.
- The sign pairing matters. Many negative rows are not just the negated `hi`; the low term may differ because two's-complement input, conversion rounding, and double-double normalization interact.
- Non-zero `lo` rows are high-value edge cases. Replacing them with `0x0p+0` or mechanically deriving them from nearby rows would weaken coverage of low-half rounding.
- The table uses `INT64_C(...)` around values that may exceed the positive signed range. This is tolerated by the existing generated-style test data, but it is sensitive to compiler interpretation of integer constant typing and should not be casually rewritten.
- The chunk starts and ends in the middle of the array. Standalone analysis cannot prove complete pattern coverage or final array syntax; those are cross-chunk properties.
- Because the file is a large generated-style data table, manual edits are prone to off-by-one row movement, accidental row deletion, or mismatched positive/negative pairs.

## Unresolved Cross-Chunk References

- Lines before 25604 define `struct testCase`, open `tests[]`, and contain the earlier test-vector ranges leading into the `0x0200000400204000` entry.
- Lines after 29802 continue the `p+60` vector sequence beginning with additional `0x100008800...` and later `0x100080...` inputs before the array closes at line 38016.
- The closing `numTests` definition is outside this chunk at line 38018.
- The visible `floatditf_test.c` declares and calls `__floatditf`, but in this checkout it includes `floatunditf_test.h` rather than `floatditf_test.h`; no direct include of `floatditf_test.h` was found in the local PPC unit-test directory during this chunk review. Whether this header is intentionally unused, generated for alternate inclusion, or affected by a local include mismatch must be reconciled outside this chunk.
- The exact double-double layout and comparison mechanics come from `DD.h` and the test driver, not from this chunk.
