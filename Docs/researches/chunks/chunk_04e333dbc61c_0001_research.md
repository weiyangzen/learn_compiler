# Chunk Research: chunk_04e333dbc61c_0001

Source path: `sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/version.version.compile.pass.cpp`
Line range: 1-7861

## Scope

This chunk is the first 7,861 lines of a generated libc++ compile-only test for C++ library feature-test macros exposed by `<version>`. It includes the file banner, generated-file warning, the only includes, and the version-dispatched preprocessor assertions for `TEST_STD_VER < 14`, `== 14`, `== 17`, `== 20`, `== 23`, and the beginning of `> 23`/C++26. The requested range ends inside the C++26 block at the opening value check for `__cpp_lib_result_of_sfinae`; the `#error` and closing `#endif` for that check are outside this chunk.

There are no C++ functions, classes, templates, namespaces, or runtime statements in this range. The "API" under test is the set of `__cpp_lib_*` macros that `<version>` should define, omit, or define with an exact `YYYYMML` value depending on selected language mode and libc++ configuration.

## APIs And Test Surface

- The test includes `<version>` and `"test_macros.h"`. `<version>` supplies the standard library feature-test macro surface; `test_macros.h` supplies `TEST_STD_VER` and libc++ test configuration support.
- The core input API is `TEST_STD_VER`, used to select one mutually exclusive standard-mode block:
  - lines 21-946: pre-C++14, requiring every listed library feature macro to be absent.
  - lines 947-1944: C++14, requiring C++14-era macros to be present with exact values and later macros to be absent.
  - lines 1945-3134: C++17 checks.
  - lines 3135-4588: C++20 checks.
  - lines 4589-6270: C++23 checks.
  - lines 6271-7861: first part of C++26 checks.
- The macro surface is broad: visible checks cover about 231 distinct `__cpp_lib_*` names and over a thousand presence/value assertions across standard modes. Examples include allocator, atomic, chrono, concepts, constexpr container/library features, filesystem, format/print, ranges, mdspan, optional/variant/expected, synchronization, text/encoding, type traits, and utility macros.
- For each applicable macro, the generated pattern is one of:
  - `#ifdef __cpp_lib_x` followed by `#error` when the feature must not be exposed in the selected mode.
  - `#ifndef __cpp_lib_x` followed by `#error` when the feature must be exposed.
  - `#if __cpp_lib_x != NNNNNNL` followed by `#error` when the exact feature-test value is required.
- Several checks are conditional on implementation or compiler capability rather than only the standard version:
  - `!defined(_LIBCPP_VERSION)` distinguishes non-libc++ implementations from libc++ in this libc++ conformance test.
  - `_LIBCPP_HAS_THREADS`, `_LIBCPP_HAS_FILESYSTEM`, `_LIBCPP_HAS_LOCALIZATION`, `_LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM`, `_LIBCPP_HAS_EXPERIMENTAL_OPTIONAL_ITERATOR`, `_LIBCPP_AVAILABILITY_HAS_PMR`, and `_LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT` gate features unavailable in some libc++ configurations.
  - `_LIBCPP_ABI_VCRUNTIME` affects `__cpp_lib_memory_resource` expectations in the C++26 block.
  - `defined(__cpp_char8_t)` gates `__cpp_lib_char8_t`.
  - `defined(__cpp_impl_destroying_delete) && __cpp_impl_destroying_delete >= 201806L` gates `__cpp_lib_destroying_delete`.
  - `__has_builtin(__builtin_is_implicit_lifetime)`, `__has_builtin(__builtin_is_virtual_base_of)`, and `__has_builtin(__builtin_is_within_lifetime)` gate newer type-trait feature macros.

## Control Flow

Control flow is entirely preprocessor-driven. The top-level `#if`/`#elif` chain selects the expected macro table for the active C++ standard mode. Inside each block, checks are linear and independent except where a feature is nested behind a configuration guard.

The repeated local flow is:

1. Determine whether a macro should exist for the selected `TEST_STD_VER` and library configuration.
2. If it should not exist, fail compilation with `#error` if it is defined.
3. If it should exist, fail compilation if it is missing.
4. If it should exist, fail compilation if its numeric value differs from the expected standard feature-test value.

Conditional implementation guards invert the assertion in their `else` branches. For example, when libc++ lacks a feature or configuration requirement, the test expects the corresponding macro to be absent and emits an error if it is present. For non-libc++ implementations, many guarded checks require the standard macro to be present because `!defined(_LIBCPP_VERSION)` is true.

The C++26 block starts at line 6271 and is still active at line 7861. The chunk boundary is not a syntactic file boundary: it stops after `#  if __cpp_lib_result_of_sfinae != 201210L`, before that value-check branch reports the mismatch and closes. Later C++26 feature checks and the final `#endif // TEST_STD_VER > 23` are outside this chunk.

## State And Data

- There is no mutable runtime state. All state is preprocessor state.
- The main state variable is `TEST_STD_VER`, which partitions the expected macro table by standard mode.
- The secondary state is implementation configuration: `_LIBCPP_VERSION` plus libc++ availability/capability macros. These decide whether an otherwise-standard feature-test macro is expected for the current library build.
- Compiler feature state is read through predefined macros and builtins, especially for `char8_t`, destroying delete, and intrinsic type traits.
- The expected values are encoded inline as long integer literals such as `201606L`, `202002L`, `202306L`, `202403L`, and `202506L`. These literals are the data model of the test; no external table is visible in the generated output.
- The generated-file warning states that the file comes from `generate_feature_test_macro_components.py`, so the authoritative source for large-scale edits is likely the generator and its feature table, not this file alone.

## Dependencies

- `<version>` is the subject under test and must define the same feature-test macros as the relevant libc++ headers would expose.
- `"test_macros.h"` provides `TEST_STD_VER` and may define or include libc++ test-environment macros used by the preprocessor checks.
- The test depends on the build system compiling the same file in multiple language modes so each `TEST_STD_VER` branch is exercised.
- libc++ configuration headers must make `_LIBCPP_VERSION`, `_LIBCPP_HAS_THREADS`, `_LIBCPP_HAS_FILESYSTEM`, `_LIBCPP_HAS_LOCALIZATION`, `_LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM`, `_LIBCPP_HAS_EXPERIMENTAL_OPTIONAL_ITERATOR`, `_LIBCPP_AVAILABILITY_HAS_PMR`, `_LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT`, and `_LIBCPP_ABI_VCRUNTIME` visible by the time `<version>` and `test_macros.h` are included.
- Compiler predefined macros and `__has_builtin` support are part of the dependency surface for feature macros that are only valid when the language/compiler offers the underlying capability.
- The generated checks implicitly depend on libc++'s feature-test macro generator and the corresponding expected-values tables staying in sync with the implementation headers.

## Risks And Edge Cases

- Because this is generated, manual edits to this file are high-risk. A local correction here may be overwritten or may diverge from other generated support-limits tests.
- The test is intentionally sensitive to exact macro values. A feature implemented with the wrong feature-test date fails just as hard as a missing macro.
- The same source tests both libc++ and, through `!defined(_LIBCPP_VERSION)` branches, generic standard-library expectations. This makes the conditional logic easy to misread: a macro can be required for non-libc++ while explicitly forbidden for libc++ because the libc++ implementation is incomplete.
- Availability and configuration guards can produce false-looking failures if a build omits threads, filesystem, localization, PMR, floating-point `to_chars`, syncstream, or optional iterator support but `<version>` still exposes a dependent feature macro.
- Compiler builtin guards mean behavior can vary by compiler version even in the same C++ standard mode.
- The requested chunk ends inside a preprocessor conditional. Any standalone syntactic analysis of only lines 1-7861 will see an unterminated branch even though the full file closes it later.
- Pre-C++14 mode asserts that even C++14 feature-test macros such as chrono/string literal support and `integer_sequence` are absent. This catches accidental leakage from `<version>` into older modes.
- The C++26 block includes many macros for features that may be unimplemented in libc++ at the time represented by this source. These are handled by `!defined(_LIBCPP_VERSION)` checks with libc++ `else` branches requiring absence, so adding an implementation requires updating both macro exposure and generated expectations.
- `_LIBCPP_ABI_VCRUNTIME` is an ABI-specific condition in the C++26 block. It can make `__cpp_lib_memory_resource` expectations differ from other libc++ configurations.

## Unresolved Cross-Chunk References

- Lines after 7861 complete the `__cpp_lib_result_of_sfinae` C++26 value check, continue the remaining C++26 macro assertions, and close the top-level `TEST_STD_VER` chain. This chunk alone cannot document the full C++26 expected table.
- The full file has 8,294 lines, so approximately the last 433 lines are outside this chunk. Visible later references in the full file include additional C++26 checks such as robust non-modifying sequence operations, sampling, saturation arithmetic, synchronization, senders, smart pointer ownership, span/string/view features, tuple-like, variant, and final `#endif` closure.
- The generator `generate_feature_test_macro_components.py` and its input feature tables are not in this chunk. They are needed to explain why each macro/value appears and how this file should be regenerated.
- The implementation of `<version>` is outside this test file. Any failing check must be traced to libc++ header macro definitions and configuration headers elsewhere in the source tree.
- `test_macros.h` is included but not visible here; this report assumes it defines `TEST_STD_VER` and participates in exposing configuration macros.
