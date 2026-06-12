# Chunk Research: chunk_b2fb42a8ec14_0034

Source path: `sources/llvm-project/compiler-rt/test/builtins/Unit/udivmodti4_test.c`  
Line range: 35087-36148

## Scope

This chunk is a contiguous slice of the `tu_int tests[][4]` initializer for the compiler-rt unit test of `__udivmodti4`, the unsigned 128-bit divide-and-remainder helper. It does not define functions, types, macros, or control structures inside the requested range; every visible line is one table row with four 128-bit constants:

1. dividend `a`
2. divisor `b`
3. expected quotient `expected_q`
4. expected remainder `expected_r`

The table rows are written as `(tu_int)<high64>uLL << 64 | <low64>uLL`, so each cell encodes a full 128-bit unsigned integer from two 64-bit words.

## APIs

No APIs are declared or exported in this chunk. The chunk contributes data consumed by APIs defined outside the range:

- `__udivmodti4(tu_int a, tu_int b, tu_int *rem)`: external compiler-rt builtin under test.
- `test__udivmodti4(tu_int a, tu_int b, tu_int expected_q, tu_int expected_r)`: harness function that calls `__udivmodti4`, compares quotient/remainder, and reports mismatches.
- `main()`: iterates over `tests` and feeds each row into `test__udivmodti4`.

The visible rows therefore form part of the test API surface indirectly: changing any literal changes expected behavior for one test vector.

## Data Pattern And State

The chunk contains 1,062 complete rows of static test data. It is entirely compile-time initialized state, with no mutation in this range.

Visible dividend coverage is concentrated on five high-boundary 128-bit values:

- `0x8000000000000000:0x8000000000000001`
- `0x8000000000000000:0x8000000080000000`
- `0x8000000000000000:0x80000000FFFFFFFF`
- `0x8000000000000000:0xFFFFFFFF00000000`
- `0x8000000000000000:0xFFFFFFFF00000001`

For those dividends, the divisor varies across a repeated boundary-value grid. The divisor set visible in this chunk includes values whose high and low words are drawn from powers, near-powers, and all-ones boundaries, including `0x0000000000000000`, `0x0000000000000001`, `0x0000000080000000`, `0x00000000FFFFFFFF`, `0x0000000100000000`, `0x0000000100000001`, `0x0000000180000000`, `0x00000001FFFFFFFF`, `0x8000000000000000`, `0x8000000000000001`, `0x8000000080000000`, `0x80000000FFFFFFFF`, `0xFFFFFFFF00000000`, `0xFFFFFFFF00000001`, `0xFFFFFFFF80000000`, and `0xFFFFFFFFFFFFFFFF` in different word positions.

The expected quotient and remainder columns encode results for unsigned 128-bit division. Many rows have small quotient high words such as zero, one, `0x2AAAAAAB`, `0x40000000`, `0x55555555`, or `0x80000000`, reflecting divisors near half-word or word-boundary ratios. Rows where the divisor exceeds the dividend show quotient zero and remainder equal to the original dividend, for example around the large-divisor cases starting near line 35119 and repeated in later dividend blocks.

## Control Flow

There is no local control flow in lines 35087-36148. Control flow is supplied by the harness outside the chunk:

- `main()` computes `N = sizeof(tests) / sizeof(tests[0])`.
- It loops from `0` to `N - 1`.
- Each row in this chunk is passed positionally to `test__udivmodti4`.
- A mismatch causes `test__udivmodti4` to print the failing 128-bit operands and expected/actual results, then `main()` exits with status `1`.

Because this chunk is in the middle of a large initializer, it relies on earlier chunks for the opening declaration and later chunks for the closing `};`, preprocessor closure, and loop.

## Dependencies

Visible expressions depend on:

- `tu_int` from `int_lib.h`, expected to be an unsigned 128-bit integer type when `CRT_HAS_128BIT` is enabled.
- C support for shifting a `tu_int` value by 64 bits. The cast before the shift is essential; shifting a plain 64-bit `uLL` by 64 would be invalid.
- The file-level `CRT_HAS_128BIT` guard. The table is only compiled when 128-bit integer support is available.
- The compiler-rt lit test requirements outside this range: `librt_has_udivmodti4` and `int128`.

## Risks

- The row format is dense and positional. Swapping quotient and remainder, dropping a comma, or editing one high/low word silently changes a test vector and may be hard to review.
- The data is generated-looking but stored as literal source. If one expected value was generated incorrectly, the harness would validate the implementation against the wrong oracle.
- This chunk begins and ends mid-table. Syntax validity cannot be determined from this slice alone because the initializer opening and closing braces are outside the requested range.
- The constants cover unsigned 128-bit boundary behavior. Any port where `tu_int` is not exactly the expected width, or where `CRT_HAS_128BIT` is inconsistently configured, would make these rows meaningless or uncompilable.
- Divisor-zero behavior is not visible in this chunk; all visible divisors appear nonzero as complete 128-bit values, but full-file validation is needed to confirm how the table handles forbidden division by zero cases elsewhere.

## Unresolved Cross-Chunk References

- The declaration of `tests[][4]` starts before this chunk at line 45.
- The table closes after this chunk at line 65327.
- The harness functions, includes, ABI macro, `tu_int` definition, and diagnostic formatting are outside this range.
- The larger generation pattern for the full test matrix is only partially visible here. Adjacent chunks are needed to confirm whether this slice is one contiguous Cartesian-product block or a hand-curated subset of boundary cases.
- Final per-file conclusions about `udivmodti4_test.c` require merging this chunk with the other chunks, especially the beginning and ending chunks that define the harness and iteration.
