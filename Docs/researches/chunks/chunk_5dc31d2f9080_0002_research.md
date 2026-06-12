# Chunk Research: chunk_5dc31d2f9080_0002

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 4439-8721

## Scope

This chunk is a contiguous middle segment of the `tests[]` initializer for the PowerPC double-double `long double` conversion tests. The visible source contains 4,283 table rows. Each row has the same schema:

```c
{ UINT64_C(<uint64 input>), <expected high double>, 0x0p+0 },
```

The first visible row is input `0x0000100004000200` with expected high component `0x1.000040002p+44`. The last visible row is input `0x00020020000a0000` with expected high component `0x1.00100005p+49`. All visible rows use `0x0p+0` as the low double-double component.

## APIs And Data Model

This chunk does not define new functions, macros, or types. It contributes entries to the already-open global `tests[]` array whose element type is visible earlier in the file as:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};
```

Each visible row provides:

- `input`: a 64-bit unsigned integer literal wrapped in `UINT64_C`, keeping literal width portable for C compilation.
- `hi`: the expected high `double` component of a PowerPC double-double `long double` result after converting `input`.
- `lo`: the expected low `double` component. In this line range it is always zero.

The data is consumed by external test drivers that include this header. The visible adjacent consumers are `floatunditf_test.c`, which calls `__floatunditf(uint64_t)`, and `floatditf_test.c`, which calls `__floatditf(int64_t)` while reusing this same table.

## Control Flow

There is no executable control flow inside this chunk. Runtime behavior is data-driven by the including test driver:

1. The driver computes `numTests` from the full `tests[]` array, defined after the closing brace outside this chunk.
2. It iterates over every table entry.
3. It assigns `tests[i].hi` and `tests[i].lo` into a `DD expected` union/struct representation.
4. It calls the conversion builtin with `tests[i].input`.
5. It compares the computed high and low double components for exact equality.

For this chunk specifically, every row asserts an exact integer-to-long-double conversion where the double-double low component should remain zero. This is expected for the visible input magnitude range because all listed integers remain exactly representable in the high `double` component.

## State And Coverage

The chunk is pure static test data. It mutates no state at runtime, but it materially expands the global test corpus. The visible rows are monotonic by input value and span several binary-exponent bands:

- `p+44`: 880 rows, from `0x0000100004000200` through the `0x000019...` region.
- `p+47`: 894 rows, beginning around `0x0000800000000011`.
- `p+48`: 1,704 rows, beginning around `0x0001000000000005`.
- `p+49`: 805 rows, ending at `0x00020020000a0000` within this chunk.

The rows sample sparse bit patterns rather than every integer. The pattern emphasizes combinations of set bits at different positions, which exercises mantissa placement and exponent normalization paths in the conversion builtins. The chunk begins and ends inside ongoing exponent groups; it is not a semantic boundary of the table.

## Dependencies

Visible dependencies from the chunk and nearby context are:

- `UINT64_C` from `<stdint.h>`, included by the C drivers before including this header.
- Hexadecimal floating constants, requiring a compiler mode that accepts C99-style hex floats.
- `struct testCase tests[]`, opened before line 4439 and closed after this chunk.
- `numTests`, computed after the array terminator outside this chunk.
- `DD` from `DD.h`, used by the drivers to compare PowerPC double-double components.
- Compiler-rt builtins `__floatunditf` and `__floatditf`, declared in the separate C test files.
- PowerPC64 little-endian test environment, as declared by the drivers with `REQUIRES: target-is-powerpc64le`.

## Risks

- Because this is generated-looking static data, a single typo in any `input` or `hi` literal can create a hard-to-debug exact-comparison failure without any local code context.
- All visible `lo` values are zero. That is appropriate for exact high-double representations in this range, but it means this chunk does not independently exercise nonzero low double-double tails.
- The same unsigned table is reused by `floatditf_test.c` for signed conversion. Values in this chunk are positive and below the signed overflow boundary, so they are compatible with signed conversion coverage, but the signed-specific negative cases must be elsewhere.
- The table depends on host/compiler interpretation of hexadecimal floating constants and PowerPC double-double layout through `DD`; portability assumptions live outside this chunk.
- The chunk boundaries split the array in the middle of rows grouped by exponent/input magnitude. Any merge or regeneration process must preserve order across chunk boundaries.

## Unresolved Cross-Chunk References

- The declaration of `struct testCase` and the start of `tests[]` are before this chunk.
- The array closing brace and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are after this chunk.
- The nonzero-low-component cases, if present, are outside this chunk.
- Inputs immediately before line 4439 continue the `p+44` region. Inputs immediately after line 8721 continue the `p+49` region starting at `0x0002002000400000`.
- The origin or generator for these test vectors is not visible in this chunk.
