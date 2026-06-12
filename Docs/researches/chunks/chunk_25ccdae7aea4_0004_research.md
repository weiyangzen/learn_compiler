# Chunk Research: chunk_25ccdae7aea4_0004

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 13028-17233

## Scope

This chunk is a contiguous middle slice of the `tests[]` initializer for PPC `__floatditf` conversion test vectors. It contains 4,206 initializer rows, one row per `struct testCase` entry:

```c
{ INT64_C(<input bits>), <expected hi double>, <expected lo double> },
```

The visible rows begin at line 13028 with input `0x0001000040000208` and expected high component `0x1.000040000208p+48`. The requested chunk ends at line 17233 with input `0xfffdfffbfdfffbff` and expected high component `-0x1.0002010002008p+49`.

## APIs And Data Contract

The file-level contract, visible outside this chunk, defines:

```c
struct testCase {
	uint64_t input;
	double hi;
	double lo;
};

struct testCase tests[] = { ... };
static const int numTests = sizeof(tests) / sizeof(struct testCase);
```

Each row in this chunk supplies:

- `input`: a 64-bit integer constant wrapped in `INT64_C(...)`, although the field type is `uint64_t`. Values with top bits set encode negative `int64_t` inputs once passed to `__floatditf`.
- `hi`: the expected high `double` component of an IBM double-double `long double`.
- `lo`: the expected low `double` component. In this chunk every visible `lo` is `0x0p+0`.

The intended consumer pattern in the PPC harness is to convert each input with `__floatditf(int64_t)`, view the returned `long double` as a double-double pair through `DD`, and compare `computed.hi`/`computed.lo` against the row's `hi`/`lo`.

## Control Flow

There is no executable control flow in this chunk. It contributes data to a file-scope array initializer.

At runtime, the surrounding test harness is expected to:

1. Iterate `i` from `0` to `numTests - 1`.
2. Load `tests[i].input`, `tests[i].hi`, and `tests[i].lo`.
3. Call `__floatditf(tests[i].input)`.
4. Compare the returned double-double components with the expected `hi` and `lo`.
5. Print diagnostics and return failure on the first mismatch.

Because this chunk is pure initializer data, any behavioral change comes from data correctness, row ordering, type interpretation, or whether the header is actually included by the harness.

## State And Data Patterns

The 4,206 rows are balanced into 2,103 positive-looking inputs (`0x000...`) and 2,103 two's-complement negative-looking inputs (`0xfff...`). Rows are generally paired: a positive input is followed by its nearby negative counterpart.

The chunk spans two high-component exponent regions:

- Lines 13028-15825 continue expected high components with exponent `p+48`.
- Lines 15826-17233 switch to expected high components with exponent `p+49`.

The first `p+49` row is:

```c
{ INT64_C(0x0002000000000022), 0x1.000000000011p+49, 0x0p+0 },
```

The immediately preceding row is:

```c
{ INT64_C(0xfffe57ffffffffff), -0x1.a80000000001p+48, 0x0p+0 },
```

All rows in this chunk expect an exactly zero low double-double component. The high component carries the exact converted value at these magnitudes.

## Dependencies

Visible file and harness dependencies include:

- `INT64_C` from `<stdint.h>` or equivalent includes in the including translation unit.
- Hexadecimal floating constants for `double` expected values.
- `struct testCase` and `tests[]` defined earlier in this same header.
- `numTests`, defined after the full initializer, depends on the complete array across all chunks.
- PPC `DD.h`, which provides the double-double view used by the harness.
- `__floatditf(int64_t)`, the compiler-rt builtin under test.

## Risks

- **Header inclusion mismatch:** `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` includes `floatunditf_test.h`, and `rg` did not find an include of `floatditf_test.h` in the PPC test directory. If unchanged elsewhere, this signed test-vector header may not be exercised by the named PPC `floatditf` harness.
- **Signedness ambiguity:** `struct testCase.input` is `uint64_t`, but the builtin prototype consumes `int64_t`. Negative test cases rely on bit-preserving conversion from stored `uint64_t` values such as `0xfffd...` into signed inputs at the call site.
- **Literal macro mismatch:** The rows use `INT64_C(...)` for constants that can exceed positive `int64_t` range. This is common in low-level tests but depends on compiler handling of these constants and the destination `uint64_t` field.
- **Boundary sensitivity:** This chunk crosses from `p+48` to `p+49` expected high components at line 15826. Off-by-one edits or row loss around that boundary would reduce coverage of exponent transition behavior.
- **Zero low component assumption:** Every row in this chunk expects `lo == 0x0p+0`. If the implementation returns a mathematically equivalent but differently normalized double-double pair, the bit/component comparison in the harness would still fail.

## Unresolved Cross-Chunk References

- The opening of `tests[]`, the `struct testCase` declaration, and the first entries are in earlier chunks.
- The continuation of the initializer after line 17233 is in later chunks; the chunk ends mid-array, immediately before more `p+49` rows.
- The final `};` and `numTests` definition are outside this chunk and are required for the harness loop bounds.
- The generation method or intended ordering of these exhaustive-looking vectors is not visible in this chunk.
- The relationship between this signed header and the currently included `floatunditf_test.h` in `ppc/floatditf_test.c` needs confirmation from adjacent chunks or repository history.
