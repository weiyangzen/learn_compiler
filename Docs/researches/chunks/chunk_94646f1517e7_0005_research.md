# Chunk Research: chunk_94646f1517e7_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 17234-21414

## Scope

This chunk is a middle slice of the `tests[]` initializer for PPC `__floatditf` test cases. The file defines `struct testCase` at the top with three fields: `uint64_t input`, `double hi`, and `double lo`; the requested range contains only initializer rows for that array.

The chunk starts and ends on complete rows, but it does not include the array declaration, closing brace, or `numTests` definition. It contains 4,181 visible test cases.

## APIs And Data Defined

- No standalone API, function, type, macro, or symbol is declared in this range.
- The chunk contributes entries to the file-scope `struct testCase tests[]` array.
- Each entry has the shape `{ INT64_C(0x...), <hex-double hi>, 0x0p+0 }`.
- Inputs are 64-bit integer bit patterns. Values with a leading `0x000...` represent positive signed `int64_t` inputs; values with a leading `0xfff...` represent two's-complement negative signed inputs.
- Expected results are represented as IBM double-double `long double` components: `hi` is the high double and `lo` is the low double. In this chunk, every `lo` value is exactly `0x0p+0`.
- The visible exponent range for `hi` is `p+49` through `p+50`: 1,510 entries have `p+49` and 2,671 entries have `p+50`.
- The first visible row is input `0x0002000402000800` with expected high double `0x1.0002010004p+49`; the last visible row is input `0x0004208080000000` with expected high double `0x1.08202p+50`.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is external:

- A PPC test driver includes a test-data header, computes `__floatditf(tests[i].input)`, and compares the resulting IBM double-double high and low components against `tests[i].hi` and `tests[i].lo`.
- This chunk therefore participates only through sequential array iteration by index.
- There are no branches, loops, calls, casts, or local computations in the requested line range.

The row pattern is mostly paired: a positive input is followed by the adjacent negative two's-complement input with the corresponding negative high double. Because the line range starts and ends inside the larger generated sequence, the positive/negative count is not perfectly balanced inside this chunk alone: 2,091 visible rows have positive `hi`, and 2,090 visible rows have negative `hi`.

## State And Data Effects

- The data is initialized at program load as part of the global `tests[]` array.
- The chunk itself mutates no state and performs no I/O.
- Test outcome state is affected indirectly: an incorrect literal in this chunk can cause the driver to report a mismatch and return failure when it reaches that index.
- Positional state matters because `numTests` is computed later from the full array size; adding or removing rows in this chunk changes total iteration count and index-to-case alignment.

## Dependencies

- The `uint64_t` and `INT64_C` names depend on `<stdint.h>` being included by the translation unit before this header is compiled.
- `double` hexadecimal floating constants require a C compiler mode that accepts C99-style hex floating literals.
- The chunk depends on the `struct testCase` declaration and `tests[]` array opener at the top of `floatditf_test.h`, outside this range.
- The full file later defines `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.
- Intended consumers are PPC compiler-rt builtin unit tests for signed 64-bit integer to IBM double-double `long double` conversion via `__floatditf`.
- The comparison representation depends on the PPC64LE IBM double-double layout used by `DD.h` or an equivalent union in the consuming test.

## Risks And Invariants

- This is dense generated oracle data. Manual edits are high risk because a syntactically valid row can still encode the wrong signed input or expected double-double value.
- The signedness of `input` is subtle: the field type is `uint64_t`, while the tested builtin takes `int64_t`. Negative tests rely on the consumer passing the stored bit pattern as a signed 64-bit argument.
- The all-zero `lo` component is an invariant for this chunk. If a future generated case needs nonzero low-double precision in this numeric band, the consuming comparison can handle it, but this chunk currently does not exercise that behavior.
- Pair ordering is an apparent invariant across most visible rows. Removing only one side of a pair would reduce signed coverage and may make generated-pattern audits harder.
- Hex floating constants encode exact expected double values; decimal reformatting or compiler/library parsing differences would undermine the purpose of the test oracle.
- The line range is not independently compilable because it is only part of an array initializer.

## Unresolved Cross-Chunk References

- The declaration of `struct testCase` and the opening of `tests[]` are before this chunk.
- Earlier and later chunks contain the surrounding generated cases for smaller and larger input magnitudes.
- The closing brace of `tests[]` and the `numTests` definition are after this chunk.
- The generator or mathematical derivation for these expected values is not visible in the requested range.
- The active PPC `floatditf` driver file should be checked with adjacent chunks or repository context: the visible `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` declares `__floatditf` but includes `floatunditf_test.h`, so direct consumption of this specific header is unresolved from this chunk alone.
