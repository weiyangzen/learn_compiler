# Chunk Research: chunk_0eaca1e852ac_0006

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/ppc/floatditf_test.h`  
Line range: 21415-25603

## Scope

This chunk is a contiguous middle slice of the large `tests[]` aggregate initializer in `floatditf_test.h`. It contains 4,189 initializer rows and no local preprocessor directives, type declarations, function definitions, loops, or closing table metadata. The enclosing declarations are outside this chunk: `struct testCase` and `struct testCase tests[] = {` appear near the top of the file, and the table closes later with `numTests`.

## APIs and Data Contract

- The visible API contribution is data-only: each row initializes one `struct testCase` entry with `{ input, hi, lo }`.
- `input` is written as an `INT64_C(0x...)` literal. In this file's enclosing contract, the field is `uint64_t input`, so high-bit values are preserved as exact two's-complement bit patterns for negative signed 64-bit inputs.
- `hi` and `lo` are C hexadecimal floating constants of type `double`. Together they represent the expected PowerPC/IBM long-double result as a double-double pair.
- The chunk covers expected `hi` exponents `p+50`, `p+53`, and `p+57`:
  - lines 21415-21805: `p+50` cases, mostly exact conversions with `lo == 0x0p+0`;
  - lines 21806-24491: `p+53` cases, where low-part compensation starts to appear around double precision boundaries;
  - lines 24492-25603: `p+57` cases, with many nonzero `lo` values for rounded or compensated results.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is supplied by the including unit test, which is expected to iterate over `tests[]` and compare the builtin conversion result for each `input` against the `hi`/`lo` expected pair. Within this chunk, control-flow significance is encoded by row order only: all rows are part of the same initializer list, so removing a comma, brace, or row changes compilation or the test vector sequence consumed by the harness.

## State and Invariants

- The table continues from a previous chunk and continues into a later chunk; this range neither opens nor closes the initializer.
- Rows are arranged as near-paired positive and negative signed-64-bit bit patterns. In this slice there are 2,094 rows beginning with `0x0...` and 2,095 rows beginning with `0xf...`.
- `lo` is zero for 2,095 rows and nonzero for 2,094 rows. Nonzero `lo` values include positive residuals such as `0x1p+0`, `0x1p+4`, and negative residuals such as `-0x1p+0`, `-0x1.8p+1`, and `-0x1.2p+3`.
- The negative input rows are not simply sign-flipped expected results. Many negative cases include a distinct low component, for example negative `p+57` rows often use `lo == -0x1p+0`, and some rounded cases use positive low residuals despite a negative `hi`.

## Dependencies

- Requires the enclosing file's `struct testCase` definition with `uint64_t input`, `double hi`, and `double lo`.
- Requires standard integer support for `uint64_t` and `INT64_C`; this header does not include `<stdint.h>` itself in the visible file-level prologue, so the including test source must provide the necessary standard headers.
- Depends on compiler support for C hexadecimal floating constants.
- Depends on the PowerPC long-double test harness semantics: `hi`/`lo` are meaningful as the expected double-double representation for `floatditf` conversion tests, not as independent scalar expectations.

## Risks

- The data is dense generated-looking test material. Hand edits are high risk because nearby rows differ by one or a few low bits, and expected `lo` signs are not always intuitively derivable from the `hi` sign.
- Since this chunk is mid-initializer, any missing comma or brace affects the entire file and may be reported far from the actual edited line.
- The `INT64_C(0xf...)` patterns are intentionally stored in an unsigned field for signed-value interpretation later. Rewriting them as decimal values, changing macro use, or changing field type interpretation could silently alter the tested inputs.
- The `p+53` and `p+57` sections exercise precision boundaries where `lo` carries rounding compensation. Treating `lo == 0` as a default or normalizing negative residuals would remove key coverage.

## Unresolved Cross-Chunk References

- The exact start of the `tests[]` initializer and the `struct testCase` declaration are outside this chunk.
- The closing `};` and `static const int numTests = sizeof(tests) / sizeof(struct testCase);` are outside this chunk.
- The including C test file, builtin symbol under test, assertion logic, and interpretation of `input` as signed or unsigned are outside this header chunk.
- The generation strategy for this table is not visible here; adjacent chunks are needed to determine whether these rows are part of a systematic sweep, random corpus, or generated boundary-case matrix.
