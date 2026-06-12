# Chunk Research: chunk_79164ae89920_0005

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatunditf_test.h`
Line range: 17192-19014

## Scope

This chunk is the final slice of the PowerPC compiler-rt `__floatunditf` unit-test data header. It remains inside the global `struct testCase tests[]` initializer for most of the range, then closes the array at line 19012 and defines `static const int numTests` at line 19014.

The visible data contains 1,820 table rows. Each row maps one `uint64_t` input to the expected IBM double-double `long double` representation split into two `double` values: `hi` and `lo`. The first row in this chunk is input `0x4000001000820000`, expected `hi = 0x1.000000400208p+62`, `lo = 0x0p+0`; the final row is input `0x7400000000000000`, expected `hi = 0x1.dp+62`, `lo = 0x0p+0`.

## APIs And Data Defined

- The chunk contributes initializer elements for the file-level `tests[]` object declared earlier in the same header as `struct testCase tests[]`.
- Each initializer has the shape `{ UINT64_C(input), hi_hex_float, lo_hex_float }`, matching the visible `struct testCase` fields `uint64_t input; double hi; double lo;`.
- Line 19014 defines `numTests` as `sizeof(tests) / sizeof(struct testCase)`. This is the only complete symbol definition visible in the chunk, and it exposes the final table length to the including test harness.
- There are no functions, macros, typedefs, includes, conditionals, or executable statements introduced in this range.

## Control Flow

This chunk has no local branches or loops. Runtime control flow is data-driven in `floatunditf_test.c`: the harness includes this header, iterates `for (i=0; i<numTests; ++i)`, calls `__floatunditf(tests[i].input)`, splits the returned `long double` through `DD`, and compares `computed.hi` and `computed.lo` exactly against the table row.

Because line 19014 computes `numTests` after the array closes, every row from this and earlier chunks participates in the loop. A malformed row in this chunk would not change control flow directly, but it would alter the oracle for one iteration and can cause the test executable to return failure.

## State And Data Effects

- The header defines static test data consumed at program startup; it has no mutable state and performs no reads or writes by itself.
- The table covers high unsigned 64-bit values whose expected double-double high components are around `p+62`, progressing from `0x1.000000400208p+62` through values such as `0x1.004...p+62`, `0x1.2...p+62`, `0x1.8...p+62`, `0x1.c...p+62`, and ending at `0x1.dp+62`.
- Most `lo` values are `0x0p+0`, indicating exactly representable high-double cases for the chosen inputs. Nonzero `lo` values exercise low-part residuals such as `0x1p+0` through `0x1p+9`, and five visible rows use negative residuals, including two `-0x1p+9` cases and two `0x48000000000002xx` cases with negative `p+8` residuals.
- The array ordering appears monotonic by input value and is semantically significant only as the order in which the harness reports the first failing case.

## Dependencies

- The header depends on earlier lines for the `struct testCase` definition and the opening `tests[]` initializer.
- `uint64_t` and `UINT64_C` are supplied by the including C file's `<stdint.h>` include; this header does not include it itself in the visible prologue.
- The including harness declares `COMPILER_RT_ABI long double __floatunditf(uint64_t);` and links against compiler-rt builtins.
- `DD.h` supplies the union or struct layout used by the harness to view a PowerPC `long double` as `hi` and `lo` doubles.
- The test is PowerPC64 little-endian gated by `// REQUIRES: target-is-powerpc64le` in `floatunditf_test.c`, so the expected split representation depends on the target ABI's double-double long-double format.
- The C compiler must accept hexadecimal floating constants and the exact `double` literal values used in the table.

## Risks And Invariants

- Numeric fidelity is the core invariant. Any change to an input literal, expected `hi`, expected `lo`, sign, exponent, or suffix can silently turn a valid oracle into a false pass or false failure.
- `numTests` must remain after the complete array initializer. Moving it before line 19012 would make `sizeof(tests)` invalid for this incomplete array definition.
- The exact double-double split matters; comparing only the mathematical `long double` value would miss errors where `hi` and `lo` are differently normalized.
- `UINT64_C` is required for portability of large unsigned constants. Removing it can produce type-width or sign issues on some hosts.
- The chunk ends the header without an include guard. Multiple inclusion would redefine `struct testCase`, `tests`, and `numTests`; current usage relies on single inclusion by the test C file.
- The table is generated-style bulk data. Manual edits are hard to review by eye, especially around adjacent rows that differ by only one low bit and expected residual.

## Unresolved Cross-Chunk References

- Lines before 17192 contain the start of `struct testCase`, the opening of `tests[]`, and thousands of earlier conversion cases for smaller input ranges and the beginning of the `0x400000100...` region.
- The row immediately before this chunk, at line 17191, is part of the same monotonic input sequence and is needed to verify continuity at the chunk boundary.
- The actual `__floatunditf` implementation is outside this test header and outside this chunk; this range only defines expected results.
- The exact `DD` representation contract is in `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h`, not in this header.
- The final per-file report should merge this chunk with earlier chunks to describe the full generated table shape, total coverage distribution, and complete input range.
