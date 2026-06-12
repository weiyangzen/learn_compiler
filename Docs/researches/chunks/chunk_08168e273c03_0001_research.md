# Chunk Research: chunk_08168e273c03_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 1-4438

## Scope

This chunk is the beginning of a large PowerPC-specific compiler-rt test data header for `__floatunditf`, the runtime helper that converts an unsigned 64-bit integer to `long double`. It defines the table element shape and opens the global test vector array, then provides the first 4,431 initializer rows.

The chunk is not a standalone translation unit and is not even a complete initializer by itself: line 7 opens `struct testCase tests[] = {`, and line 4438 is still inside that initializer. The array closes much later in the file, followed by `numTests`.

## APIs And Data Definitions

Lines 1-5 define:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

The fields model one expected IBM double-double `long double` result:

- `input`: unsigned 64-bit operand passed to `__floatunditf`.
- `hi`: expected high `double` component of the resulting PowerPC `long double`.
- `lo`: expected low `double` component.

Line 7 starts the global array:

```c
struct testCase tests[] = {
```

Lines 8-4438 are initializer records of the form:

```c
{ UINT64_C(<hex input>), <hex-float high double>, 0x0p+0 },
```

Within this chunk every `lo` value is `0x0p+0`; no low residual component is exercised here. The represented inputs begin at `0x0000000000000061` and, by the chunk boundary, reach `0x0000100004000060`. The `hi` literals cover binary exponents visible as `p+6`, `p+10`, `p+13`, `p+17`, `p+18`, `p+22`, `p+26`, `p+29`, `p+31`, `p+35`, `p+37`, `p+38`, `p+40`, `p+43`, and `p+44`.

## Control Flow

There is no executable control flow in this header chunk. It contributes static test data consumed by `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.c`.

The external harness includes this header, then iterates `for (i = 0; i < numTests; ++i)`, assigns `expected.hi` and `expected.lo` from `tests[i]`, computes `computed.ld = __floatunditf(tests[i].input)`, and fails if either `computed.hi` or `computed.lo` differs exactly from the expected double components.

## State

The chunk introduces mutable global storage through `struct testCase tests[]`; it is not declared `static` or `const` in the header. In normal use the header is included by only the single PowerPC test C file, so this does not create multiple-definition pressure.

The table state is append-only data. This chunk opens the array and appends 4,431 records, but the full array size is unknown until later chunks close the initializer and define `numTests`.

## Dependencies

This chunk depends on prior declarations supplied by the including translation unit:

- `uint64_t` from `<stdint.h>`.
- `UINT64_C` from `<stdint.h>`.
- C99 hexadecimal floating literals for the expected `double` values.
- PowerPC IBM double-double layout assumptions from the consuming harness and `DD.h`, where `long double` is overlaid with `{ double hi; double lo; }`.

Runtime behavior depends on:

- `__floatunditf(uint64_t)`, declared in the test C file with `COMPILER_RT_ABI`.
- `DD` from `DD.h` to compare the returned `long double` as two `double` fields.
- The test requirement `target-is-powerpc64le`, because the component order and representation are target-specific.

## Risks

- The header has no include guard and defines global objects, so it is safe only under the intended single-include test pattern.
- Exact `double` component comparison is intentionally strict; any change in IBM long-double representation, endian assumptions, or component ordering will cause failures unrelated to the numeric value alone.
- The table is generated-looking and very large. Manual edits risk silent corruption of expected literals, duplicated rows, or broken numeric coverage.
- Because this chunk ends mid-array, reviewing or transforming it independently can misread the syntax as incomplete. The closing brace and `numTests` definition are outside this range.
- This chunk contains only `lo == 0x0p+0` cases, so it does not cover conversions that require a nonzero low double-double component. Those appear to be handled by later table ranges.

## Unresolved Cross-Chunk References

- The array initializer continues at line 4439 with more rows beginning at `0x0000100004000200`; later chunks are needed for the rest of the generated test coverage.
- The array terminator `};` and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are outside this chunk.
- Nonzero `lo` expectations are not visible in this chunk, so the transition point where the table begins testing double-double residuals must be found in a later chunk.
- The origin or generator for these vectors is not visible in the chunk; no comments here explain the selection strategy or expected coverage model.
