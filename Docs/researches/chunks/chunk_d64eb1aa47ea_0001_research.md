# Chunk Research: chunk_d64eb1aa47ea_0001

Source path: `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/double_fixed_precision_to_chars_test_cases_4.hpp`
Line range: 1-2686

## Scope

This chunk is the opening portion of a libc++ `charconv.msvc` fixed-format double precision test-data header. It contains the copyright/license header, include guard, dependencies, `using namespace std;`, and the beginning of `inline constexpr DoublePrecisionToCharsTestCase double_fixed_precision_to_chars_test_cases_4[]`.

The visible data is a generated-style table of `std::to_chars` expectations for `double` values formatted with `chars_format::fixed` and explicit precision. The table is aimed at extreme small-magnitude doubles with maximum mantissas, where fixed formatting produces very long decimal strings. Lines 14-2682 contain 230 complete initializer entries: one subnormal maximum-mantissa case `0x0.fffffffffffffp-1022`, followed by normal maximum-mantissa cases from `0x1.fffffffffffffp-1022` through `0x1.fffffffffffffp-794`. Lines 2683-2686 begin the next entry, `0x1.fffffffffffffp-793`, but only the first part of that initializer is visible in this chunk.

## APIs And Entry Points

- Defines the header guard macro `DOUBLE_FIXED_PRECISION_TO_CHARS_TEST_CASES_4_HPP`.
- Includes `<charconv>` for `std::chars_format`.
- Includes local `"test.hpp"` for `DoublePrecisionToCharsTestCase`.
- Exposes one namespace-scope variable:
  - `inline constexpr DoublePrecisionToCharsTestCase double_fixed_precision_to_chars_test_cases_4[]`

The array is consumed by `sources/llvm-project/libcxx/test/std/utilities/charconv/charconv.msvc/test.cpp`, where each entry is passed to `test_floating_to_chars(t.value, t.fmt, t.precision, t.correct)`.

Each initializer has the shape:

```cpp
{<double hex literal>, chars_format::fixed, <precision>, <expected decimal string>}
```

The `DoublePrecisionToCharsTestCase` contract, defined in `test.hpp`, is:

```cpp
struct DoublePrecisionToCharsTestCase {
    double value;
    chars_format fmt;
    int precision;
    const char* correct;
};
```

## Data Pattern

The chunk starts with a comment documenting the purpose: testing the maximum mantissa because it generates the most digits for each exponent. The first visible test uses the largest subnormal significand at exponent `-1022`; the remaining complete entries use the largest normal significand with exponents increasing by one from `-1022` to `-794`.

The precision field decreases as the binary exponent increases. The first two entries have precision `1074`; subsequent normal entries generally step downward one precision digit per exponent. By the last complete entry in this chunk, `0x1.fffffffffffffp-794`, the precision is `846`. The incomplete `0x1.fffffffffffffp-793` entry starts with precision `845`.

Expected results are represented as adjacent C++ string literals. Each expected string starts with `"0."` followed by many decimal digits, with leading zero runs and the exact decimal expansion tail for the corresponding binary floating-point value at the requested fixed precision. Compile-time string literal concatenation makes each expected value a single `const char*`.

## Control Flow

There is no runtime control flow inside this chunk. It is declarative test data. Runtime iteration occurs in `test.cpp`, outside this file, by ranging over `double_fixed_precision_to_chars_test_cases_4` and invoking the shared floating-point `to_chars` test helper for each case.

The only compile-time flow-related behavior is C++ header inclusion:

1. The include guard prevents duplicate definitions within one translation unit.
2. `inline constexpr` permits this array definition in a header without violating the one-definition rule across translation units.
3. Adjacent string literals are concatenated by the compiler before being bound to the `correct` pointer field.

## State And Data Ownership

- The array has static storage duration and is immutable due to `constexpr`.
- The expected strings are string literals with static storage duration.
- No dynamic allocation, mutation, I/O, or synchronization appears in this chunk.
- The data depends on exact source spelling: changes to any digit, precision, exponent, `chars_format`, or initializer boundary directly change the expected behavior of the libc++ test.
- The chunk does not close the array or include guard; both are completed later in the same source file.

## Dependencies

- Standard library dependency:
  - `<charconv>` supplies `std::chars_format`; the file uses `chars_format::fixed` after `using namespace std;`.
- Local test dependency:
  - `"test.hpp"` supplies `DoublePrecisionToCharsTestCase` and related test-case structures.
- Consumer dependency:
  - `charconv.msvc/test.cpp` includes this header and runs each array element through `test_floating_to_chars`.
- Language dependencies:
  - Hexadecimal floating-point literals such as `0x1.fffffffffffffp-1022`.
  - Header-level `inline constexpr` variable support.
  - Compile-time concatenation of adjacent string literals.

## Risks And Edge Cases

- The line range ends in the middle of the `0x1.fffffffffffffp-793` initializer. Any per-file report must merge this chunk with the following chunk to avoid treating the visible partial string as a complete test case.
- The data is extremely typo-sensitive. A single digit edit in an expected string can silently turn a correct regression test into a false failure or false pass.
- Precision and exponent values are tightly coupled. The visible pattern suggests generated expectations; manual edits that preserve the decimal string but alter precision, or vice versa, would invalidate the test intent.
- The use of `using namespace std;` at header scope is acceptable in this test-data context but would be risky in production headers. Here it affects any including translation unit after inclusion.
- Very long string literals and many large constexpr entries increase compile-time and object/test binary size. This is expected for exhaustive precision testing but relevant when diagnosing slow or memory-heavy libc++ test builds.
- The first case is a subnormal maximum-mantissa value, while the rest of the visible complete sequence is normal maximum-mantissa values. Tools that infer the sequence only from `0x1.fffffffffffffp-*` entries may accidentally skip the subnormal boundary case.

## Unresolved Cross-Chunk References

- The `0x1.fffffffffffffp-793` case begins at line 2683 and continues beyond line 2686. Its full expected string and closing initializer are in the next chunk.
- The remainder of `double_fixed_precision_to_chars_test_cases_4[]`, the closing `};`, and the closing `#endif` are outside this chunk.
- Earlier sibling headers `double_fixed_precision_to_chars_test_cases_1.hpp`, `_2.hpp`, and `_3.hpp` define related fixed-format precision cases and are needed to understand the full fixed-format test partitioning.
- The exact behavior of `test_floating_to_chars`, including assertion style and buffer handling, is defined in `test.cpp`/`test.hpp` outside this chunk.
