# Chunk Research: chunk_9afe73e1fd01_0002

Source path: `sources/gcc/libstdc++-v3/testsuite/tr1/5_numerical_facilities/special_functions/17_hyperg/check_value.cc`
Line range: 4972-9921

## Scope

This chunk is a middle slice of the generated TR1 hypergeometric-function conformance test data. It contains no executable control logic of its own. Instead, it contributes `const testcase_hyperg<double>` arrays and matching `const double tolerNNN` tolerance constants that are consumed by the shared `test(...)` harness and `main()` later in the file.

The requested range starts inside the existing `data099` table, then contains complete fixture groups `data100` through `data197`, and ends inside the beginning of `data198`. Every complete group follows the same layout: a GSL comparison statistics comment, a 19-element table over `x` values from approximately `-0.9` through `0.9`, and a tolerance constant used for the relative-error assertion.

## APIs And Entry Points

- `data099[19]` and `toler099`: this chunk includes only the final positive-`x` entries of `data099` plus its tolerance. The table declaration and GSL statistics header are in the previous chunk.
- `data100[19]` through `data197[19]`: complete fixture arrays in this range. Each array element is a `testcase_hyperg<double>` initializer with fields matching the surrounding file's convention: expected value `f0`, parameters `a`, `b`, `c`, input `x`, and trailing unused/error slot `0.0`.
- `toler100` through `toler197`: tolerance constants paired with the complete tables in this chunk. All are `2.5000000000000020e-13` except `toler136`, which is `5.0000000000000039e-13`, and `toler161`, which is `2.5000000000000015e-12`.
- `data198[19]`: the chunk begins this table and includes entries through the `x=0.1` row at line 9921. The remaining entries and `toler198` are outside the requested range.

The arrays and tolerance symbols are file-scope constants, not functions. Their external behavioral role is established by later calls of the form `test(dataNNN, tolerNNN)` in `main()`.

## Fixture Coverage

The complete fixture groups in this chunk cover these parameter regions for `std::tr1::hyperg(a, b, c, x)`:

- `a=1`: tail of `b=10,c=8` in `data099`; complete `b=10,c=10` in `data100`; complete `b=20,c=2,4,6,8,10` in `data101`-`data105`.
- `a=2`: complete grid for `b=0,0.5,1,2,5,10,20` and `c=2,4,6,8,10` in `data106`-`data140`.
- `a=5`: complete grid for `b=0,0.5,1,2,5,10,20` and `c=2,4,6,8,10` in `data141`-`data175`.
- `a=10`: complete grid for `b=0,0.5,1,2` and `c=2,4,6,8,10` in `data176`-`data195`; complete `b=5,c=2,4` in `data196`-`data197`; start of `b=5,c=6` in `data198`.

The fixture comments report each table's absolute and relative deviation from GNU Scientific Library reference values. For the complete groups in this range, many maximum relative errors are around `1e-15`, while zero-`b` rows are exact identity cases with zero reported deviation. Some high-growth positive-`x` cases have large absolute deviations but small relative deviations, for example `a=5,b=20,c=2` and `a=2,b=20,c=2`, because expected values grow very quickly near `x=0.9`.

## Control Flow

There is no branching or runtime loop in this chunk. Runtime flow is indirect:

1. The translation unit initializes these file-scope constant arrays and tolerances.
2. Later `main()` calls `test(data099, toler099)` through `test(data198, toler198)` and beyond.
3. The shared `test` template iterates over each 19-element array, calls `std::tr1::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`, computes absolute and relative differences from `data[i].f0`, and verifies `max_abs_frac < toler`.

Within this chunk, the only "flow" is the ordered progression of generated datasets through a parameter grid. The `x` values inside each full table are monotonic from negative to positive, using the same 19-point sweep. Each table has exactly one tolerance constant immediately after its initializer list.

## State And Data

- The chunk defines immutable file-scope data only. There is no mutable state, no static local state, and no side effect.
- Each complete table has 19 rows and is strongly tied to `testcase_hyperg<double>` from `specfun_testcase.h`.
- The data encodes reference values generated against GSL, as stated in the file prologue and in each table's comment block.
- The test state affected at runtime is outside this chunk: `test(...)` uses the table's `f0`, `a`, `b`, `c`, and `x` values to update local `max_abs_diff` and `max_abs_frac`, then `VERIFY`s the tolerance comparison.
- The tolerance constants are deliberately much looser than the comment-reported relative errors. They are regression thresholds for libstdc++'s implementation rather than exact copies of the GSL residuals.

## Dependencies

This chunk depends on definitions and harness code outside the requested line range:

- `testcase_hyperg<double>` is declared by the included `specfun_testcase.h` and determines the field order used by all initializer rows.
- The executable API under test is `std::tr1::hyperg`, made visible by `<tr1/cmath>` and enabled by the DejaGnu option `-D__STDCPP_WANT_MATH_SPEC_FUNCS__`.
- `std::numeric_limits`, `std::abs`, and `VERIFY` are used by the later `test` template, not in this chunk directly.
- The reference data depends on GSL-generated expected values; the file comments state the comparison source, but GSL is not linked or called by this test at runtime.
- DejaGnu directives at the file top select C++11, disable floating-point contraction, and add `-ffloat-store` on selected targets. Those directives affect how this fixture data is compiled and evaluated.

## Risks And Edge Cases

- The chunk boundaries split two arrays. `data099` is incomplete at the start of the range, and `data198` is incomplete at the end. Any per-file merger must stitch those with adjacent chunk reports before treating dataset counts as complete.
- The highest-growth cases near `x=0.9` have very large expected values and sometimes large absolute GSL residuals. The harness asserts relative error only when both actual and expected values are materially above epsilon, so these tables mainly stress relative accuracy and overflow/rounding behavior.
- `b=0` tables are identity cases where the hypergeometric value is exactly `1` across the sweep. They are useful sentinel fixtures but provide limited coverage of the nontrivial series/evaluation paths.
- Tolerances are keyed by symbol name rather than embedded in the arrays. A mismatch between `dataNNN` and `tolerNNN` in later `main()` calls would silently change the effective threshold for that fixture.
- The data is dense generated numeric code. Manual edits risk preserving syntax while corrupting a parameter, expected value, or tolerance; table comments provide only aggregate checks and do not independently validate every row.
- The test's relative-error gate ignores rows where either `f0` or computed `f` is close to zero. That behavior is outside this chunk but relevant to interpreting fixtures with small negative-`x` values.

## Unresolved Cross-Chunk References

- The beginning of `data099`, including its GSL statistics comment and negative/zero `x` rows, is before line 4972.
- The end of `data198`, its closing brace, `toler198`, and subsequent `data199` onward are after line 9921.
- The file prologue, includes, `VERIFY` definition, and `testcase_hyperg` include are outside this chunk.
- The `test` template and `main()` calls that actually consume `data099` through `data198` are later in the file, around lines 12291-12518.
- The implementation of `std::tr1::hyperg` is in libstdc++ special-function code outside this test file; this chunk only supplies expected values for that API.
