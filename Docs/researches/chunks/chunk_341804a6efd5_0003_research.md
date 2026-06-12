# Chunk Research: chunk_341804a6efd5_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 8787-13027

## Scope

This chunk is a middle slice of the large `tests[]` initializer for PowerPC `__floatditf` conversion test data. It contains 4,241 consecutive `struct testCase` rows. Each row has the shape `{ INT64_C(<input>), <expected_hi_double>, <expected_lo_double> }`.

The slice is data-only. It defines no functions, macros, types, includes, declarations, or executable statements. The enclosing type and array declaration are before this range, and the array continues after this range.

The visible entries cover signed 64-bit inputs whose expected high double component has binary exponents `p+44`, `p+47`, and `p+48`:

- `p+44`: 1,843 rows.
- `p+47`: 1,788 rows.
- `p+48`: 610 rows in the visible range.

All visible `lo` fields are `0x0p+0`, so this chunk only exercises cases where the IBM double-double low component is zero.

## APIs And Data Defined

The chunk contributes test-vector elements to the global array declared earlier as:

- `struct testCase { uint64_t input; double hi; double lo; }`
- `struct testCase tests[] = { ... }`

The input field uses `INT64_C(...)` constants but is stored in a `uint64_t` member. Negative signed inputs are represented by their two's-complement 64-bit bit patterns, for example values starting with `0xffff...` or `0xfffe...`.

The expected result is represented as two C99 hexadecimal floating constants:

- `hi`: the expected high double component of the converted `long double`.
- `lo`: the expected low double component, always zero in this range.

Rows appear in positive/negative pairs. The visible slice has 2,120 positive `hi` entries and 2,121 negative `hi` entries because the requested line range starts on a negative member of a pair. Examples at the range edges:

- Starts at line 8787 with `0xffffefffffbf7eff` expected as `-0x1.00000408101p+44`.
- Continues immediately after previous `p+44` cases and later advances through `p+47`.
- Ends at line 13027 with `0xfffeffffbffffdfd` expected as `-0x1.000040000203p+48`.

## Control Flow

There is no local control flow in this chunk. Runtime flow is supplied by the test driver that includes the completed header and iterates the array:

1. The driver computes `numTests` from the full array size.
2. For each row, it assigns `expected.hi = tests[i].hi` and `expected.lo = tests[i].lo`.
3. It calls `__floatditf(tests[i].input)`.
4. It compares the returned `long double` as a double-double pair against the expected `hi` and `lo` fields.
5. A mismatch prints the input and expected/computed components and exits with failure.

This chunk affects the loop only by adding data rows and expected values; it does not choose branches directly.

## State And Data Effects

The chunk initializes static test data. It has no mutable state, no I/O, and no side effects by itself.

When consumed by the test driver, these rows become the expected oracle for signed 64-bit integer to IBM long double conversion in the mid/high magnitude region. Because all `lo` values are zero, this chunk checks exact representation in the high double for the selected input patterns, not nonzero residual behavior.

Important data invariants visible in this slice:

- The `input` bit pattern and the sign of `hi` are correlated: low positive patterns such as `0x000010...` have positive `hi`, while corresponding two's-complement patterns such as `0xffffeff...` have negative `hi`.
- Pairing is generally adjacent, with the negative expected magnitude offset by one integer step from the positive pattern because of two's-complement negation.
- Hex-float exponents increase by groups, but the chunk boundaries split groups; this range begins inside a `p+44` group and ends inside a `p+48` group.
- `lo` remains zero throughout this slice, while later parts of the file eventually contain nonzero low components for larger magnitudes.

## Dependencies

- Earlier lines in `floatditf_test.h` provide `struct testCase`, the `tests[]` declaration, and the first part of the initializer.
- Later lines in the same header continue the initializer, close the array, and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.
- The constants require `<stdint.h>` or equivalent visibility for `uint64_t` and `INT64_C`; the test driver includes `<stdint.h>` before including test-data headers.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` declares `COMPILER_RT_ABI long double __floatditf(int64_t);`, includes the test data, includes `DD.h`, and performs the conversion comparison.
- `DD.h` provides the union or layout helper used to view an IBM `long double` as `hi` and `lo` double components.
- The implementation under test is compiler-rt's `__floatditf` builtin for signed 64-bit integer to `long double` conversion on PowerPC long-double targets.

## Risks And Invariants

- Any changed input literal or expected hex-float literal changes the test oracle. The file is mostly generated data, so manual edits are easy to make incorrectly and hard to review visually.
- The `input` member is `uint64_t`, while `__floatditf` takes `int64_t`; the test relies on preserving the 64-bit bit pattern when passing `tests[i].input` to the signed parameter.
- Boundary rows are partial with respect to the generation pattern. A chunk-local reader cannot validate pair completeness at lines 8787 or 13027 without neighboring chunks.
- All visible low components are zero. This should not be generalized to the full file, because later high-magnitude signed cases include nonzero `lo` values.
- The expected values use exact C99 hex floating syntax. Decimal rewrites, formatting changes that alter precision, or compiler modes that do not accept hex floats would affect the test.
- The row count contributes to `numTests`; adding or removing a comma/row in this range changes every later index and the total loop count.
- The surrounding test is PowerPC-specific and assumes IBM double-double layout through `DD.h`; interpreting the same data on an IEEE binary128 `long double` target would not test the same representation.

## Unresolved Cross-Chunk References

- Lines before 8787 contain the file's declarations and the earlier part of the same `tests[]` initializer, including the positive partner immediately before this chunk's first negative row.
- Lines after 13027 contain the rest of the `p+48` group, later exponent ranges, rows with nonzero `lo` components, the array terminator, and `numTests`.
- The exact generation algorithm or source used to choose these integer patterns is not present in this slice.
- The driver currently visible in `floatditf_test.c` declares `__floatditf` but includes `floatunditf_test.h`; whether this is an intentional local state, a known upstream issue, or outside this chunk's intended consumer contract is unresolved from this chunk alone.
- The implementation details of `__floatditf` and the `DD` helper layout are external to this header chunk.
