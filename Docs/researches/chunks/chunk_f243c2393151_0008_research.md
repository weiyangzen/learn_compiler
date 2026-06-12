# Chunk Research: chunk_f243c2393151_0008

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 29803-34029

## Scope

This chunk is a middle-to-late slice of the large PowerPC compiler-rt expected-result table for signed 64-bit integer to IBM double-double `long double` conversion. It contributes 4227 contiguous initializer rows to the already-open `struct testCase tests[]` array. The slice starts at line 29803 with input bit pattern `0xeffff77fffffff7f` and ends at line 34029 with input bit pattern `0xbffffffeeffbffff`.

The chunk is entirely declarative test data. It contains no function definitions, local variables, loops, branches, preprocessor directives, includes, or array closing syntax. All visible lines are initializer elements of the same three-field shape:

```c
{ INT64_C(<hex64>), <expected high double>, <expected low double> },
```

The visible cases focus on high-magnitude signed inputs whose expected high component is mostly around exponents `p+60` and `p+62`. These rows are far enough into the table that many values require a non-zero low component, including positive low residuals for positive inputs and both negative and positive residual encodings for negative two's-complement inputs.

## APIs And Data Contracts

- The chunk contributes to the file-level API-like data object `tests[]`, a global `struct testCase` array defined earlier in the header.
- Each row matches the file's `struct testCase` contract: `uint64_t input`, `double hi`, and `double lo`.
- The `input` field is written with `INT64_C(...)` hexadecimal constants, even though the struct field is `uint64_t`. Inputs with high bit set represent signed negative `int64_t` values when passed to `__floatditf`.
- The `hi` and `lo` fields are C hexadecimal floating constants. They are intended to match the two `double` fields of the PPC double-double `long double` representation, as exposed by `DD.h`.
- This chunk does not define or reference `numTests`; the final array size remains a cross-chunk concern.

The visible consuming driver is `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c`: it declares `COMPILER_RT_ABI long double __floatditf(int64_t)`, populates a `DD expected` value from `tests[i].hi` and `tests[i].lo`, calls `__floatditf(tests[i].input)`, and compares the resulting `DD` high and low components.

## Control Flow

There is no direct runtime control flow in this chunk. Its only execution effect is static initialization of part of `tests[]`.

At runtime, external control flow is supplied by the PPC test driver:

- iterate from `i = 0` to `numTests - 1`;
- read each row from `tests[]`;
- call `__floatditf` with the row's `input`;
- compare the computed `DD.hi` and `DD.lo` against the row's expected pair;
- print diagnostic output and return failure on the first mismatch.

Ordering is still significant for diagnostics and coverage continuity. Since the driver stops at the first failed row, any incorrect entry in this chunk can hide later failures in this same chunk or in chunk 9.

## State And Invariants

- This chunk mutates no state directly, but it expands the global `tests[]` array state initialized by the full header.
- All 4227 visible lines matched the expected initializer syntax during inspection.
- The rows continue a generated-looking positive/negative pairing pattern. Positive inputs below `0x8000000000000000` appear beside negative two's-complement inputs above it.
- The chunk starts immediately after chunk 7. Line 29802 contains a positive case for `0x1000088000000080`; this chunk begins with the corresponding nearby negative case `0xeffff77fffffff7f`, so pair boundaries can cross chunk boundaries.
- The chunk ends immediately before chunk 9. Line 34030 continues with the next positive case `0x4000000110080000`, so the final negative row in this chunk is also part of a cross-boundary sequence.
- The expected high-double exponents in this chunk are concentrated at `p+60` and `p+62`; no `p+61` rows were visible in this range.
- Many rows have `lo = 0x0p+0`, but non-zero residuals are common. Examples include small positive residual powers such as `0x1p+0`, `0x1p+4`, and `0x1p+9`, negative residuals such as `-0x1p+0`, `-0x1.08p+5`, and boundary-compensation residuals such as `0x1.fcp+6` or `0x1.ffp+8`.
- Some negative input rows have a negative `hi` but positive `lo`, for example line 29803. This is consistent with double-double normalization near rounding boundaries, not a simple sign mirroring of the previous positive row.

## Dependencies

Visible direct dependencies:

- `struct testCase` and `tests[]` are defined earlier in the same header.
- `uint64_t` and `INT64_C` must be provided by the including translation unit, normally through `<stdint.h>`.
- The compiler must support C hexadecimal floating constants.

Visible repository-level dependencies:

- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h` defines the `DD` union that interprets `long double` as `{ double hi; double lo; }`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` is the nearby signed-conversion driver that loops over `tests[]` and `numTests`.
- The runtime function under test is `__floatditf(int64_t)`, implemented in compiler-rt for PPC long-double conversion.
- Later lines of this same header must close `tests[]` and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.

One unresolved integration detail remains visible outside the chunk: the nearby `ppc/floatditf_test.c` includes `"floatunditf_test.h"` rather than `"floatditf_test.h"`, even though it declares and calls signed `__floatditf`. This chunk cannot determine whether that is intentional, generated-test drift, or a copy/paste defect.

## Risks And Edge Cases

- Boundary risk: the chunk begins and ends inside logical input-pair sequences, so chunk-local review cannot validate all adjacent positive/negative relationships.
- Signedness risk: the table stores signed inputs through a `uint64_t` field and later passes them to an `int64_t` parameter. The test relies on the intended two's-complement reinterpretation for high-bit-set constants.
- Literal risk: large `INT64_C(0x...)` constants with the high bit set can depend on compiler and `<stdint.h>` macro behavior for type selection and diagnostics.
- Representation risk: expected `hi`/`lo` values encode IBM double-double layout. They are not portable expectations for IEEE binary128 or non-PPC `long double`.
- Precision risk: rows with non-zero `lo` are sensitive to exact normalization and rounding of the compiler-rt implementation. Seemingly small changes in `hi` can require compensating changes in `lo`.
- Maintenance risk: because this is a huge generated-looking table, manual edits are easy to misorder or mistype. A single malformed line can break compilation of the full test; a single wrong literal can cause an early runtime failure.
- Harness-risk outside this chunk: the visible signed test driver's diagnostic string says `__floatunditf`, and its include currently references `floatunditf_test.h`; both can mislead triage or prevent this header's rows from being exercised by that specific driver.

## Unresolved Cross-Chunk References

- Lines before 29803 define `struct testCase`, open `tests[]`, and provide earlier initializer rows. This chunk depends on that open array context.
- Chunk 7 owns line 29802, which appears to be the positive-side neighbor for this chunk's first negative row.
- Chunk 9 owns line 34030 and later rows, continuing the sequence that starts at this chunk's end.
- The `tests[]` closing brace and `numTests` definition are outside this chunk, near the end of the file.
- Whole-file research must confirm whether `floatditf_test.h` is actually included by the signed PPC test driver or whether the observed `"floatunditf_test.h"` include is an integration bug.
- Whole-file research must also validate the full distribution of exponent bands and low-component normalization patterns across all nine chunks.

## Summary

Lines 29803-34029 are a data-only segment of the PPC signed 64-bit to double-double conversion fixture. The chunk adds 4227 expected `input`, `hi`, and `lo` rows to the global `tests[]` array, mainly covering high-magnitude values around `p+60` and `p+62` with many non-zero low residuals. Its main risks are cross-boundary pair interpretation, exact PPC double-double representation assumptions, and the unresolved include mismatch in the visible signed test driver.
