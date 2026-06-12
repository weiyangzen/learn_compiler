# Chunk Research: chunk_2af9e5c50a4c_0003

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`  
Line range: 8722-12956

## Scope And Role

This chunk is a contiguous middle slice of the `tests[]` initializer for the PowerPC compiler-rt builtin test data used by `floatunditf_test.c`. The header defines `struct testCase { uint64_t input; double hi; double lo; };`, then initializes `struct testCase tests[]`; this range contributes 4,235 rows to that array and does not declare new types, functions, macros, or control structures.

Each visible row maps one unsigned 64-bit integer input to the expected IBM double-double `long double` representation produced by `__floatunditf(uint64_t)`. The second field is the expected high `double`; the third field is the expected low `double`. The harness later compares both components exactly through the `DD` union-like helper in `DD.h`.

## APIs And Data Exposed

- The chunk contributes entries to the global `tests[]` array declared near the top of the header.
- Entries use `UINT64_C(...)` for 64-bit integer literals and C99 hexadecimal floating constants for exact `double` values.
- The visible input range begins at `0x0002002000400000` and ends at `0x0200004220000000`.
- The expected high-double exponents visible in this chunk are `p+49`, `p+50`, `p+53`, and `p+57`.
- The `lo` field is usually `0x0p+0` in the `p+49` and `p+50` parts, starts carrying one-unit residuals around the `p+53` precision boundary, and becomes more common in the `p+57` cases where the converted integer has bits below the high double's retained precision.
- Some low components are negative, for example cases where the high component is rounded upward and the low component compensates downward.

## Control Flow

There is no executable control flow in this header chunk. Control flow is supplied by `floatunditf_test.c`, which includes this header, iterates `for (i = 0; i < numTests; ++i)`, assigns `expected.hi` and `expected.lo` from `tests[i]`, calls `__floatunditf(tests[i].input)`, and fails if either double component differs.

Within this chunk, the only ordering behavior is data ordering: rows are emitted as a dense, generated-looking sequence of unsigned input patterns and expected results. The row order is significant only because the harness traverses the array in declaration order and reports the failing input value.

## State And Invariants

- This chunk stores immutable test-vector data only. There is no mutable state, no static local state, and no side effect in the chunk itself.
- Every row has exactly three fields matching `struct testCase`: unsigned input, expected high double, expected low double.
- The high and low fields encode an IBM double-double value. The expected `long double` value is represented by assigning those two doubles into `DD expected`, not by evaluating a single `long double` literal in the table.
- Rows with `lo == 0x0p+0` expect the high double alone to represent the converted integer exactly.
- Rows with nonzero `lo` test the double-double residual path. Positive low components preserve dropped lower bits; negative low components compensate cases where the high double rounded above the exact integer.
- The table relies on exact hexadecimal floating literals. Decimal conversion or formatting churn would be a semantic change, not a cosmetic one.
- The array remains open at both ends of this chunk: the declaration starts before line 8722 and the closing `};` plus `numTests` definition occur after this range.

## Dependencies

- `floatunditf_test.c` declares `COMPILER_RT_ABI long double __floatunditf(uint64_t);`, includes this header, includes `DD.h`, and performs the exact component comparison.
- `DD.h` supplies the PowerPC IBM double-double view used to assign/read `long double` as `hi` and `lo` doubles.
- `<stdint.h>` supplies `uint64_t` and `UINT64_C`; it is included by the C test before this header is included.
- The test has a `target-is-powerpc64le` requirement, so the table is tied to the platform ABI and double-double layout expected by the PowerPC compiler-rt builtins tests.
- The final `numTests` value is computed outside this chunk with `sizeof(tests) / sizeof(struct testCase)`, so every row in this chunk directly increases the executed test count.

## Risks And Edge Cases

- A single literal typo can silently change a strict expected result and cause either a false failure or a missed conversion regression.
- The nonzero `lo` cases are the highest-risk rows because they test precision beyond one binary64 component. They include positive low parts such as `0x1p+0`, `0x1p+4`, and larger residuals, plus negative compensating residuals such as `-0x1p+0` and `-0x1p+4`.
- Chunk-local validation cannot confirm that the generated sequence is complete; neighboring chunks provide the prior and subsequent input patterns.
- Because this is a header defining actual objects, including it from more than one translation unit in the same linked test would create duplicate definitions. The current harness includes it once.
- Exact comparison of double-double components means equivalent numeric `long double` values with a different high/low split would still fail. That is intentional for ABI-level builtin testing but makes the data sensitive to representation conventions.
- The chunk crosses precision regimes. Rows before `p+53` mostly exercise exact binary64 representability; later rows exercise rounding and residual construction for unsigned 64-bit inputs.

## Unresolved Cross-Chunk References

- Earlier chunks contain the start of `struct testCase`, the `tests[]` declaration, and all rows before input `0x0002002000400000`.
- Later chunks continue the table after input `0x0200004220000000`, close `tests[]`, and define `static const int numTests`.
- The table generation method is not visible in this chunk. Whether the inputs are exhaustive for selected bit patterns or generated by a script must be inferred from adjacent project history or external generation tooling.
- The implementation of `__floatunditf` is outside this test-data header; this chunk only defines expected observable results.
- This is only a chunk report. It does not merge adjacent chunk reports and does not mark any checklist item complete.
