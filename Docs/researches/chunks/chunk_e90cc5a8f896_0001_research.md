# Chunk Research: chunk_e90cc5a8f896_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.ops/string_compare/size_size_string_size_size.pass.cpp`  
Line range: 1-4725

## Scope

This chunk is the opening and majority body of a libc++ conformance test for:

`basic_string::compare(size_type pos1, size_type n1, const basic_string& str, size_type pos2, size_type n2 = npos) const`

The covered range contains the LLVM license banner, libc++ test metadata, includes, helper templates, and a large generated table of test cases. It defines complete `test0<S>()` through `test42<S>()` functions and the beginning of `test43<S>()`. The chunk ends before `test43<S>()` returns and before the later aggregate runner and `main()`.

The chunk does not implement library behavior; it validates the standard-library API by constructing strings, calling `compare`, normalizing the returned sign, and asserting expected ordering or `std::out_of_range` behavior.

## APIs and Test Helpers

- `sign(int x)` normalizes a comparison result to `-1`, `0`, or `1`. The tests intentionally validate only ordering sign, not the exact integer magnitude returned by `basic_string::compare`.
- `template <class S> test(...)` is the primary helper for the six-argument compare overload. It accepts a source string `s`, `pos1`, `n1`, comparison string `str`, `pos2`, `n2`, and expected comparison indicator `x`.
- `template <class S> test_npos(...)` tests the five-argument overload where `n2` is omitted and defaults to `npos`. This helper is defined in this chunk but not called within lines 1-4725.
- `template <class S> bool test0()` through `test42()` are complete generated constexpr-capable test tables. Each returns `true` after running 100 straight-line `test(...)` calls.
- `template <class S> bool test43()` begins at line 4632. Lines 4632-4725 contain the first 94 `test(...)` calls for that function, but its final calls, `return true`, and closing brace are outside this chunk.

The helper templates require `S` to behave like `std::basic_string<char>`: constructible from string literals, exposing `size_type`, `size()`, and the target `compare(pos1, n1, str, pos2, n2)` overload. Later chunks instantiate this with `std::string` and a `min_allocator` string.

## Control Flow

The only branching in the executable helper logic is in `test(...)` and `test_npos(...)`:

- If `pos1 <= s.size()` and `pos2 <= str.size()`, the helper calls the relevant `compare` overload and asserts that `sign(compare_result) == sign(x)`.
- If either position is beyond the corresponding string size, the helper expects `std::out_of_range` when exceptions are enabled and the evaluation is not constant evaluation.
- In the exception path, reaching the call without an exception triggers `assert(false)`. Catching `std::out_of_range` confirms that at least one position was invalid.
- Invalid-position exception checks are skipped when `TEST_HAS_NO_EXCEPTIONS` is defined, and also skipped during constant evaluation through `TEST_IS_CONSTANT_EVALUATED`.

The generated `testN<S>()` functions have no loops or internal decisions. They execute a fixed sequence of `test(...)` calls and return `true`. The chunk covers 4394 direct calls to `test(...)`: 4300 from complete `test0` through `test42`, plus 94 from the partial `test43`.

## Test Matrix and State

The tests use temporary `S` objects constructed from the literals `""`, `"abcde"`, `"abcdefghij"`, and `"abcdefghijklmnopqrst"`, covering string lengths 0, 5, 10, and 20. The position and count arguments exercise:

- empty substrings and zero-length comparisons;
- `pos == size()` as a valid end-position case;
- `pos > size()` as an invalid-position case expected to throw outside constant evaluation;
- counts smaller than, equal to, and larger than the remaining substring length;
- lexicographic comparisons where ordering is determined by first differing character;
- prefix/equal-content comparisons where ordering is determined by effective substring length after count truncation.

There is no persistent mutable state. State is local to each helper call: temporary strings, size checks, the comparison result, and assertion outcomes. `TEST_CONSTEXPR_CXX20` marks the relevant helpers and test tables so later chunks can use them in `static_assert` when testing C++20 constexpr string behavior.

## Dependencies

Visible standard-library dependencies:

- `<string>` for `std::basic_string` and the compare overload under test.
- `<stdexcept>` for `std::out_of_range`.
- `<cassert>` for runtime assertions.

Visible libc++ test-suite dependencies:

- `test_macros.h` supplies `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, `TEST_IGNORE_NODISCARD`, and `TEST_STD_VER` used later in the file.
- `min_allocator.h` is included here but its allocator type is only instantiated in a later chunk.
- The `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME` lit directive disables this test in a known unsupported configuration.

Behavioral dependencies:

- `compare` must clamp `n1` and `n2` to the remaining lengths after valid positions.
- `compare` must throw `std::out_of_range` when `pos1 > s.size()` or `pos2 > str.size()`.
- The test assumes ordinary `char_traits<char>` lexicographic ordering for lowercase ASCII literals.

## Risks and Edge Cases

- The file is a generated-looking straight-line matrix. Manual edits to individual expected values are high-risk because nearby cases differ only by one position, count, or expected sign.
- The test normalizes results with `sign`, so it validates ordering but not the exact magnitude returned by `compare`.
- Invalid-position coverage depends on exceptions and non-constant evaluation. Builds with exceptions disabled do not validate the throwing path.
- The chunk alone is not a complete translation unit: it ends inside `test43<S>()`, and the aggregate runner plus `main()` are outside the requested range.
- `test_npos(...)` is present but unused in this chunk, so its runtime and constexpr coverage must be confirmed in later lines.
- Position boundary cases are subtle: `pos == size()` is valid and yields an empty substring, while `pos > size()` should throw before comparing content.

## Unresolved Cross-Chunk References

- `test43<S>()` continues after line 4725. The final six calls, `return true`, and closing brace are in the next chunk.
- Later chunks define `test44<S>()` through `test55<S>()`, including the first visible calls to `test_npos(...)`.
- The aggregate `template <class S> void test()` that invokes all `testN` functions and the C++20 `static_assert` block are outside this range.
- `main()` is outside this chunk and is responsible for instantiating the templates for `std::string` and `std::basic_string<char, std::char_traits<char>, min_allocator<char>>`.
- Any final assessment of full-file coverage must combine this chunk with the later functions that complete the matrix and drive the test.
