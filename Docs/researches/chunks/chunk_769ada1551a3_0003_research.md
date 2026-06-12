# Chunk Research: chunk_769ada1551a3_0003

Source path: `sources/gcc/libstdc++-v3/testsuite/ext/special_functions/hyperg/check_value.cc`
Line range: 9922-12568

## Scope

This chunk is the final segment of a libstdc++ testsuite source file for `__gnu_cxx::hyperg`, the Gauss hypergeometric special function. It contains the tail of generated expected-value fixtures and the complete local execution harness that validates every fixture set in the file.

The chunk begins in the middle of `data198`, then defines `toler198`, complete fixture arrays `data199` through `data245`, their tolerances, the templated `test` function, and `main()`.

## APIs And Data Contracts

- `const testcase_hyperg<double> dataNNN[19]`: each fixture array stores 19 samples. Each row has the expected value `f0`, parameters `a`, `b`, `c`, test point `x`, and a trailing `0.0` field from the `testcase_hyperg` record layout.
- `const double tolerNNN`: per-array maximum relative-error tolerance consumed by `test`.
- `template<typename Ret, unsigned int Num> void test(const testcase_hyperg<Ret> (&data)[Num], Ret toler)`: validates one fixture array by recomputing `__gnu_cxx::hyperg(data[i].a, data[i].b, data[i].c, data[i].x)`.
- `int main()`: runs `test(data001, toler001)` through `test(data245, toler245)` and returns `0` if all `VERIFY` checks pass.

The visible fixture arrays cover high-parameter combinations with `a=10` or `a=20`, `b` in `{0, 0.5, 1, 2, 5, 10, 20}` depending on the block, `c` in `{2, 4, 6, 8, 10}`, and `x` sweeping from `-0.9` to `0.9` in 0.1 increments. The comments above each array record comparison statistics against GSL: maximum absolute error, maximum relative error, mean error, variance, and standard deviation.

Notable local tolerances are mostly `2.5000000000000020e-13`; `data210`, `data226`, and `data240` use `5.0000000000000039e-13`.

## Control Flow

The test harness is simple and linear:

1. `main()` calls `test` once for each numbered fixture/tolerance pair.
2. `test` initializes `eps`, `max_abs_diff`, and `max_abs_frac`.
3. For each datum, it computes `f = __gnu_cxx::hyperg(a, b, c, x)` and compares it with `f0`.
4. It tracks `max_abs_diff` for diagnostics, but the only enforced condition is relative error.
5. Relative error is considered only when both `f0` and `f` have magnitude greater than `10 * epsilon`.
6. `VERIFY(max_abs_frac < toler)` fails the testsuite case if the maximum relative error exceeds the fixture tolerance.

The generated data block has no branching beyond the harness loop. Runtime cost is fixed at 245 arrays times 19 values, so 4655 `hyperg` evaluations for the complete file.

## State

All fixture data and tolerance values are file-scope `const` objects. The harness uses only stack-local variables inside `test`; it does not mutate global state and has no persistent caches or I/O in this chunk.

`max_abs_diff` is computed but not asserted in this non-debug path. It is useful only indirectly if the earlier `VERIFY` macro definition emits diagnostics that reference local variables.

## Dependencies

Visible dependencies from this chunk:

- `testcase_hyperg<Ret>`: record type used for fixture rows; defined outside this chunk via `specfun_testcase.h`.
- `__gnu_cxx::hyperg`: implementation under test, enabled by the file-level special-functions configuration outside this chunk.
- `std::numeric_limits<Ret>::epsilon()` and `std::abs`: standard library facilities included before this chunk.
- `VERIFY`: testsuite assertion macro defined before this chunk, normally from `testsuite_hooks.h`, with an alternate debug definition under `__TEST_DEBUG`.

The fixture comments state that expected values are generated against GSL, but this test source does not call GSL at runtime.

## Risks And Edge Cases

- The line range starts mid-array for `data198`; the array declaration and most of that fixture belong to the preceding chunk, while this chunk contains its final entries and `toler198`.
- Several visible arrays intentionally exercise extremely large values near `x=0.9`, including magnitudes up to around `1e+46`. These stress overflow margins, cancellation, and relative-error behavior in `__gnu_cxx::hyperg`.
- Some arrays have very large absolute differences from the GSL values but tiny relative error. The harness enforces only relative tolerance, so absolute-error regressions for huge values are not independently caught.
- The relative-error update skips samples when either computed or expected magnitude is not greater than `10 * epsilon`. If a computed result becomes `NaN`, the magnitude comparison against `eps` can be false, potentially preventing that datum from updating `max_abs_frac`.
- `max_abs_frac` starts at `-1`; if every datum in an array were skipped by the epsilon guard, the final `VERIFY` would pass. The current visible fixture sets generally include nonzero expected values, but the harness contract relies on at least one comparable datum per array.
- `main()` references `data001` through `data197`, whose definitions are outside this chunk. Any missing or renamed earlier fixture breaks compilation even though the final harness is located here.

## Unresolved Cross-Chunk References

- File prologue, DejaGnu directives, includes, `VERIFY` definition, and `testcase_hyperg` declaration are outside this chunk.
- `data001` through `data197` and `toler001` through `toler197` are outside this chunk but are all consumed by `main()`.
- The start of `data198` is outside this chunk; only its final rows and tolerance are visible here.
- Whole-file research should merge this chunk with earlier fixture chunks to describe the complete parameter grid and ensure every `main()` call has a matching fixture definition.
