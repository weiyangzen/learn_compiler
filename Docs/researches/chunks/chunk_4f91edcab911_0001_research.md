# Chunk Research: chunk_4f91edcab911_0001

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`
Line range: 1-4475

## Scope

This chunk covers the opening portion of a large PowerPC compiler-rt unit-test data header for signed 64-bit integer to IBM double-double `long double` conversion. It defines the shared test-case record type and begins the global `tests[]` initializer. The chunk is entirely declarative: there are no functions, loops, branches, macros, includes, or preprocessor guards in the visible range.

The visible data starts with small positive and negative signed 64-bit inputs around 97, then progresses through generated-looking bit-pattern cases up to values around `0x0000002200000800` / `0xffffffddfffff7ff`, whose expected high-double component is near `+-0x1.1000004008p+37`. The array is still open at line 4475; later chunks must provide the remaining rows, the closing `};`, and the `numTests` definition.

## APIs And Data Contracts

- `struct testCase` is declared at lines 1-5 with three fields:
  - `uint64_t input`: the raw 64-bit test input bit pattern.
  - `double hi`: expected high component of the resulting IBM double-double value.
  - `double lo`: expected low component of the resulting IBM double-double value.
- `struct testCase tests[]` begins at line 7. This is a translation-unit-scope array definition, not a declaration. It has external linkage unless the including source gives it internal linkage indirectly, which it does not.
- Lines 8-4475 contribute 4468 array elements. Each element has the shape `{ INT64_C(<hex64>), <double-hex-literal>, <double-hex-literal> },`.
- In this chunk all `lo` values are exactly `0x0p+0`. Later chunks are needed to determine where, and why, non-zero or negative low components enter the signed conversion test corpus.
- The array depends on the including source having already included `<stdint.h>` or another header that defines `uint64_t` and `INT64_C`. The header itself does not include prerequisites.
- The array depends on C99 hexadecimal floating constants such as `0x1.84p+6` and `-0x1.1000004008p+37`.

The implied consumer contract, visible from nearby files, is a PowerPC-specific test driver that iterates `i = 0 .. numTests - 1`, assigns `expected.hi = tests[i].hi`, `expected.lo = tests[i].lo`, computes `__floatditf(tests[i].input)`, and compares the `DD` high/low double fields against the expected pair. This chunk provides only the early `tests[]` entries needed by that loop.

## Control Flow

There is no runtime control flow in this chunk. Its only behavioral effect is compile-time initialization of a global array.

The control flow that consumes this data is outside the chunk:

- The test driver declares `COMPILER_RT_ABI long double __floatditf(int64_t)`.
- It loops over `numTests`.
- It converts each `tests[i].input` through `__floatditf`.
- It compares the resulting `DD` representation against `tests[i].hi` and `tests[i].lo`.
- It prints and exits on the first mismatch.

Because this header is data-only and the array is contiguous, ordering matters only to diagnostics and coverage grouping; there is no early-exit behavior inside the data itself. A single malformed initializer in this chunk can prevent the full test translation unit from compiling, and a single incorrect expected tuple can fail the runtime test at the matching index.

## State And Invariants

- This chunk introduces global mutable storage through `tests[]`. The test driver treats it as read-only, but the array is not declared `const`.
- `numTests` is not visible here. The full file defines it after the array closes, so this chunk is structurally incomplete on its own.
- The positive and negative entries appear in adjacent pairs for the same or nearby magnitude. Example at lines 8-11:
  - `0x0000000000000061` expects `0x1.84p+6`.
  - `0xffffffffffffff9e` expects `-0x1.88p+6`.
  - `0x0000000000000062` expects `0x1.88p+6`.
  - `0xffffffffffffff9d` expects `-0x1.8cp+6`.
- The negative input rows are represented as two's-complement 64-bit hex patterns stored in a `uint64_t` field. The conversion to the `int64_t` argument type happens at the call site.
- In this chunk, each negative expected `hi` is slightly offset from the positive partner because the paired two's-complement constants represent `-(n + 1)`-style neighbors for many rows, not simply the sign-negation of the previous positive row.
- Every visible expected low component is zero, so these rows primarily test cases where the IBM double-double result is exactly representable in a single double high component.
- The visible exponent range grows from `p+6` to `p+37`. This is still below the highest signed 64-bit cases found later in the file.

## Dependencies

Visible direct dependencies:

- `uint64_t` and `INT64_C` from `<stdint.h>`.
- C99/C11 support for hexadecimal integer and floating constants.
- The PowerPC double-double test support type `DD` is not used in this header, but is required by the consuming `.c` file to interpret `hi` and `lo` as a `long double`.

Visible repository-level dependencies:

- `sources/llvm-project/compiler-rt/lib/builtins/ppc/floatditf.c` implements `long double __floatditf(int64_t)` using `DD`, a split high/low double calculation, and constants `0x1.0p32` and `0x1.0p52`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.c` is the nearby signed-conversion test driver. It compares `__floatditf` output against a `tests[]` table and `numTests`.
- `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/DD.h` supplies the double-double representation used by the driver and implementation.
- Later lines of this same header complete the `tests[]` definition and define `static const int numTests = sizeof(tests) / sizeof(struct testCase);`.

One notable cross-file issue visible during research: the nearby `ppc/floatditf_test.c` currently includes `"floatunditf_test.h"` rather than `"floatditf_test.h"`. That means this header may not be the active data source for the visible signed test driver unless another build path or generated include substitution uses it. The chunk itself cannot resolve whether this is intentional, stale, or a copy/paste defect.

## Risks And Edge Cases

- Header self-sufficiency risk: the chunk has no include guard and no prerequisite includes. It must be included exactly once in a context that has already provided `uint64_t` and `INT64_C`.
- Linkage risk: `tests[]` is a non-`static` array definition in a header. Multiple inclusion across translation units would create duplicate definitions.
- Signedness risk: `input` is `uint64_t`, but the target function takes `int64_t`. Values above `INT64_MAX` rely on conversion from unsigned 64-bit to signed 64-bit preserving the intended two's-complement bit pattern on the tested platform.
- Constant-type risk: many `INT64_C(0xffff...)` constants are outside the positive signed 64-bit range as written. Their exact type and diagnostics depend on the platform's `<stdint.h>` macro expansion and compiler handling of large hexadecimal constants.
- Completeness risk: this chunk opens `tests[]` but does not close it. Any parser or research consumer must merge with later chunks to see the full initializer, total test count, and whether later rows introduce non-zero low components.
- Coverage interpretation risk: because every visible `lo` is zero, this chunk does not exercise the double-double residual component. It still tests the early integer-to-high-double mapping and signed two's-complement interpretation.
- Diagnostic typo risk outside this chunk: the visible signed test driver prints `"Error on __floatunditf"` even though it calls `__floatditf`. That does not affect execution, but can mislead failure triage.

## Unresolved Cross-Chunk References

- The closing brace and semicolon for `tests[]` are outside lines 1-4475.
- `numTests` is outside this chunk and therefore cannot be validated from this slice alone.
- The full distribution of inputs, including the transition to high exponents near `p+62` and rows with `lo = -0x1p+0`, appears later in the file.
- It is not visible in this chunk whether all generated positive/negative pairings are complete or whether any rows are intentionally asymmetric.
- The active include relationship for `floatditf_test.h` versus `floatunditf_test.h` is unresolved from this chunk. The nearby test driver appears to consume the unsigned header despite calling `__floatditf`.

## Summary

Lines 1-4475 define the record schema and first 4468 initializer rows for a generated PowerPC signed 64-bit-to-double-double conversion test table. The chunk has no executable logic, but it establishes the global `tests[]` state consumed by the test loop. Its main integration hazards are header-level linkage/prerequisite assumptions, reliance on two's-complement signed reinterpretation at the call site, and incompleteness because the array and `numTests` are finalized only in later chunks.
