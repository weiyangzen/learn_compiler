# Chunk Research: chunk_9f2d7a6094bb_0001

Source path: `sources/llvm-project/libcxx/test/std/strings/basic.string/string.modifiers/string_replace/size_size_T_size_size.pass.cpp`

Line range: 1-3976

## Scope

This chunk is the opening portion of a libc++ conformance test for `std::basic_string::replace(size_type pos1, size_type n1, const T& t, size_type pos2, size_type n = npos)`, with the effective `T` intended to be string-view-like. It contains the test metadata and includes, two reusable templated assertion helpers, complete generated-style test functions `test0` through `test35`, and the beginning of `test36`. The chunk ends in the middle of `test36`, so full function completion and all top-level invocation logic are outside this range.

## APIs and Local Interfaces

- `test<S, SV>(S s, S::size_type pos1, S::size_type n1, SV sv, S::size_type pos2, S::size_type n2, S expected)` is the main local test helper. It verifies the five-argument replacement overload that supplies an explicit source count `n2`.
- `test_npos<S, SV>(S s, S::size_type pos1, S::size_type n1, SV sv, S::size_type pos2, S expected)` is a parallel helper for the overload where the source count argument is omitted and therefore defaults to `npos`. This helper is defined in this chunk but not visibly used in lines 1-3976.
- `test0<S, SV>()` through `test35<S, SV>()` are complete `TEST_CONSTEXPR_CXX20 bool` case-bucket functions. Each returns `true` after making many `test(...)` calls.
- `test36<S, SV>()` starts at line 3913 and is incomplete within this chunk. Lines 3914-3976 continue the same case matrix, mostly covering `S("abcdefghij")` with `pos1` values at or beyond the source string end.

The local helper APIs are templates over `S` and `SV`. The static assertions require that `S` and `SV` are not the same type and that their `size_type` widths match. This is consistent with the file comment that the test is mostly exercising string-view conversion behavior rather than replacing from another `basic_string`.

## Control Flow

The `test` helper is the main control-flow hub:

1. Copy the input string to `s0` and record `old_size`.
2. If both replacement position `pos1` and source-view position `pos2` are in range, call `s.replace(pos1, n1, sv, pos2, n2)`.
3. After a valid replacement, assert libc++ internal string invariants, exact equality with `expected`, the expected size formula, and ASan string annotations via `is_string_asan_correct(s)`.
4. If either position is out of range and exceptions are enabled at runtime, call `replace` expecting `std::out_of_range`, then assert that the string is unchanged.

The `test_npos` helper follows the same branch structure but calls `s.replace(pos1, n1, sv, pos2)` and computes the inserted range length as `min(S::npos, sv.size() - pos2)`, effectively consuming to the end of the source view.

The `test0`-`test35` functions are flat deterministic sequences with no loops or mutation besides the mutation performed inside each helper call. The case matrix proceeds through combinations of:

- destination strings `""`, `"abcde"`, and `"abcdefghij"`;
- destination replacement positions including `0`, interior positions such as `1`, end positions such as `5` and `10`, and out-of-range positions such as `1` for an empty string, `6` for `"abcde"`, and `11` for `"abcdefghij"`;
- destination erase counts including `0`, small values, exact/end-reaching values, and counts larger than the remaining destination length;
- source views `""`, `"12345"`, `"1234567890"`, and `"12345678901234567890"`;
- source positions from valid starts and ends through one-past-invalid sentinel values;
- source counts from `0` through values exceeding the available source suffix.

Expected strings named `"can't happen"` appear only in cases where the helper should take the exception path and never compare `s` to `expected`; this chunk relies on the helper's range guard to prevent those sentinel expected values from being observed on valid paths.

## State and Invariants

There is no shared global state in this chunk. State is local to each helper invocation:

- `s` is passed by value, mutated by `replace`, and checked against `expected`.
- `s0` preserves the original string for strong exception/no-modification checks.
- `old_size`, `xlen`, and `rlen` model the standard replacement length behavior.

The important invariants checked are:

- `replace` should preserve libc++ `basic_string` internal invariants after successful mutation.
- the resulting string content must match the hand-authored expected literal;
- the resulting size must equal `old_size - min(n1, old_size - pos1) + min(n2, sv.size() - pos2)`;
- for the explicit-count helper, libc++ ASan string annotations must remain correct;
- invalid `pos1` or `pos2` must throw `std::out_of_range` without modifying the destination string, when runtime exceptions are available.

The helpers are marked `TEST_CONSTEXPR_CXX20`, but exception-path testing is guarded with `!TEST_IS_CONSTANT_EVALUATED`, so compile-time evaluation covers only non-throwing valid cases.

## Dependencies

This chunk depends on standard headers:

- `<string>` for `std::basic_string` and the tested member API;
- `<stdexcept>` for `std::out_of_range`;
- `<algorithm>` for `std::min`;
- `<cassert>` for `assert`.

It also depends on libc++ test support:

- `test_macros.h` for `TEST_CONSTEXPR_CXX20`, `TEST_HAS_NO_EXCEPTIONS`, `TEST_IS_CONSTANT_EVALUATED`, and related portability macros;
- `min_allocator.h`, included here for allocator-type instantiations that are likely invoked later in the file;
- `asan_testing.h` for `is_string_asan_correct`;
- `LIBCPP_ASSERT`, including access to the libc++ extension `s.__invariants()`.

The file-level `UNSUPPORTED: GCC-ALWAYS_INLINE-FIXME` directive is visible in this chunk and affects test-suite scheduling rather than in-program control flow.

## Risks and Edge Cases

- The chunk is dominated by hand-expanded case data. The main maintenance risk is a single incorrect expected literal, especially in cases where `n1` or `n2` exceed the available suffix and are clipped by the standard semantics.
- The sentinel expected value `"can't happen"` is safe only if the helper correctly routes every invalid-position case into the exception branch. If exceptions are disabled, those invalid cases are effectively skipped rather than tested.
- `test_npos` lacks the explicit `is_string_asan_correct(s)` check that `test` performs after successful mutation. If later chunks use `test_npos`, ASan annotation coverage for the default-count overload may be weaker in this file.
- The helpers assume `sizeof(S::size_type) == sizeof(SV::size_type)`, which is true for intended string/string_view pairings but constrains any future custom `SV` test type.
- The test calls `s.__invariants()`, a libc++ internal extension. This is appropriate in libc++ tests but makes the file non-portable outside the libc++ test harness.
- The chunk boundary splits `test36`, so any analysis of whether the `"abcdefghij"` out-of-range matrix is complete requires the next chunk.

## Unresolved Cross-Chunk References

- `test36` begins in this chunk but its closing body and `return true` are outside the requested line range.
- Later test bucket functions `test37` and beyond, the driver function that instantiates `S`/`SV`, and `main` are outside this chunk. The exact type combinations for `std::string`, allocator variants, and string-view types must be resolved from later chunks.
- `test_npos` is defined here but no call is visible in lines 1-3976. Its usage, if any, must be confirmed in later chunks.
- The final compile-time/runtime assertion strategy, including any `static_assert` use of these `TEST_CONSTEXPR_CXX20` functions, is outside this chunk.
