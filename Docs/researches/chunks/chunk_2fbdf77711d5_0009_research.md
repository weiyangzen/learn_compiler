# Chunk Research: chunk_2fbdf77711d5_0009

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 34030-38018

## Scope

This chunk is the final slice of `floatditf_test.h`. It starts in the middle of the `tests[]` initializer and runs through the closing `};` plus:

```c
static const int numTests = sizeof(tests) / sizeof(struct testCase);
```

The chunk contains no function bodies and no local branching logic. Its behavior is entirely data-driven: each row provides one `struct testCase` initializer for the signed 64-bit integer to IBM PowerPC double-double `long double` conversion test.

## APIs And Data Shape

The rows in this chunk use the file-level schema defined before the chunk:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

Each initializer has the shape:

```c
{ INT64_C(<64-bit hex bits>), <expected high double>, <expected low double> },
```

The exposed symbols completed by this chunk are:

- `tests`: the file-level test case array begun before line 34030 and closed at line 38016.
- `numTests`: a `static const int` count derived from `sizeof(tests) / sizeof(struct testCase)` at line 38018.

Although `input` is declared as `uint64_t`, this header uses `INT64_C(...)` constants. Values with the high bit set, such as `0xbffffffb...` and `0x8bffffffffffffff`, represent the two's-complement bit patterns for negative `int64_t` test inputs when consumed by the signed `__floatditf(int64_t)` test driver.

The `hi` and `lo` fields are C99 hexadecimal floating constants. Together they encode the expected PowerPC double-double `long double` result as two `double` words, matching the `DD` union used by the test harness.

## Covered Test Values

This chunk covers large-magnitude signed integer conversion cases near exponent `+62`, from:

- First chunk row at line 34030: `0x4000000110080000`, expected `hi = 0x1.00000004402p+62`, `lo = 0x0p+0`.
- Final data rows at lines 38014-38015: `0x7400000000000000` and `0x8bffffffffffffff`, expected `+/-0x1.dp+62` with the negative low word `-0x1p+0`.

The range is not a simple linear sweep. It is a generated-looking set of boundary and perturbation cases around large signed values. The visible clusters include:

- Values just above `0x4000000000000000`, where many expected high words are near `0x1.000000...p+62`.
- Paired positive and negative bit patterns, usually adjacent rows, where the negative case is the signed complement counterpart and often has a low component such as `-0x1p+0`, `-0x1.2p+3`, or a positive carry-style residual like `0x1.ffp+8`.
- Low-bit perturbations around the same high magnitude, for example inputs ending in `...0001`, `...0002`, `...0004`, `...0010`, `...0080`, `...0200`, and similar powers or combinations.
- Higher clusters around `0x4800...`, `0x6000...`, `0x6100...`, and `0x7000...`, ending near `0x7400000000000000`.

The chunk includes 3,986 initializer rows from lines 34030-38015, then closes the array and computes the count.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow is supplied by `floatditf_test.c`, which:

- Iterates from `i = 0` to `i < numTests`.
- Copies `tests[i].hi` and `tests[i].lo` into an expected `DD`.
- Calls `__floatditf(tests[i].input)`.
- Compares the computed double-double `hi` and `lo` words for exact equality.
- Returns failure on the first mismatching row.

Because this chunk terminates the array and defines `numTests`, any syntax error, missing comma, missing closing brace, or incorrect array count would affect all consumers of the header, not only these tail rows.

## State

The state contributed by this chunk is static test data. There is no mutation in the header itself.

Important state properties:

- `tests` is a non-`const` global array as declared earlier in the file, but the intended use is read-only test data.
- `numTests` is `static const int`, giving internal linkage to each translation unit including the header.
- The line order is significant only because the driver reports and stops on the first failure; it does not otherwise encode control dependencies.
- The final `numTests` value depends on every chunk of the same array, including rows before line 34030.

## Dependencies

Visible and inferred dependencies for this chunk:

- Earlier lines of `floatditf_test.h` define `struct testCase` and open `struct testCase tests[] = {`.
- `stdint.h` is needed for `uint64_t` and `INT64_C`; the including `.c` file includes it before this header in the observed test harness.
- C99 hexadecimal floating-point literal support is required for `0x1...p+62` constants.
- The PowerPC double-double layout is interpreted through `DD.h`, where a `long double` is viewed as `{ double hi; double lo; }`.
- The consuming API is `COMPILER_RT_ABI long double __floatditf(int64_t);` in `floatditf_test.c`.

## Risks

- The chunk begins mid-initializer table. It cannot compile or be reasoned about independently without the declaration and opening brace from earlier chunks.
- The `input` field is `uint64_t` while `__floatditf` accepts `int64_t`. Rows above `INT64_MAX` rely on the consuming compiler/platform interpreting the stored bit pattern as the intended negative signed value when passed to `__floatditf`.
- Expected `hi`/`lo` values are exact double-double bit-level expectations. Small changes to long double representation, endianness assumptions, or the `DD` union layout would invalidate comparisons.
- Most rows are generated numeric data with no comments. Manual edits are high-risk because nearby positive/negative rows encode subtle rounding and residual-low-word behavior.
- The associated test driver currently prints `__floatunditf` in its error message and was observed to include `floatunditf_test.h`, not this header. That cross-file mismatch is outside this chunk but relevant when tracing whether these data rows are actually exercised by `floatditf_test.c`.

## Unresolved Cross-Chunk References

- The `struct testCase` definition and `tests[]` array opening are before line 34030.
- All rows before line 34030 contribute to the same `tests` array and to the `numTests` value computed here.
- The first row in this chunk continues the numeric sequence from line 34029; the local pattern only makes full sense with the preceding cluster.
- There is no next data chunk after this range: line 38016 closes the initializer, line 38018 defines `numTests`, and the file ends at line 38018.
