# Chunk Research: chunk_e24d5d81dbea_0002

Source: `sources/llvm-project/libcxx/test/std/language.support/support.limits/support.limits.general/version.version.compile.pass.cpp`
Line range: 7862-8294

## Scope

This chunk is the final slice of libc++'s generated `<version>` feature-test macro compile test for the C++26 dialect block (`#elif TEST_STD_VER > 23`). It contains only preprocessor assertions; there are no C++ functions, classes, templates, runtime statements, or local data structures.

The visible code validates that selected `__cpp_lib_*` feature-test macros are either defined with their expected Standard value in C++26 mode, or absent when libc++ marks the feature as unimplemented or when a configuration guard disables the underlying facility. The chunk ends by closing the whole C++26 branch with `#endif // TEST_STD_VER > 23` and re-enabling clang-format.

The first visible line is a chunk-boundary continuation: line 7862 is the `#error` body for the `__cpp_lib_result_of_sfinae != 201210L` check that began in the previous chunk.

## API Surface

The "API" under test is the set of feature-test macros exported by `<version>`. Visible expected-present checks in this range are:

- `__cpp_lib_robust_nonmodifying_seq_ops == 201304L`
- `__cpp_lib_sample == 201603L`
- `__cpp_lib_saturation_arithmetic == 202603L`
- `__cpp_lib_scoped_lock == 201703L`, when thread support is available or the implementation is not libc++
- `__cpp_lib_semaphore == 201907L`, under the same thread guard
- `__cpp_lib_shared_mutex == 201505L`, under the same thread guard
- `__cpp_lib_shared_ptr_arrays == 201707L`
- `__cpp_lib_shared_ptr_weak_type == 201606L`
- `__cpp_lib_shared_timed_mutex == 201402L`, under the same thread guard
- `__cpp_lib_shift == 202202L`
- `__cpp_lib_smart_ptr_for_overwrite == 202002L`
- `__cpp_lib_source_location == 201907L`
- `__cpp_lib_span == 202002L`
- `__cpp_lib_span_at == 202311L`
- `__cpp_lib_ssize == 201902L`
- `__cpp_lib_sstream_from_string_view == 202306L`
- `__cpp_lib_starts_ends_with == 201711L`
- `__cpp_lib_stdatomic_h == 202011L`
- `__cpp_lib_string_contains == 202011L`
- `__cpp_lib_string_resize_and_overwrite == 202110L`
- `__cpp_lib_string_subview == 202506L`
- `__cpp_lib_string_udls == 201304L`
- `__cpp_lib_string_view == 202403L`
- `__cpp_lib_syncbuf == 201803L`, when experimental syncstream support is enabled or the implementation is not libc++
- `__cpp_lib_three_way_comparison == 201907L`
- `__cpp_lib_to_address == 201711L`
- `__cpp_lib_to_array == 201907L`
- `__cpp_lib_to_underlying == 202102L`
- `__cpp_lib_transformation_trait_aliases == 201304L`
- `__cpp_lib_transparent_operators == 201510L`
- `__cpp_lib_tuple_element_t == 201402L`
- `__cpp_lib_tuples_by_type == 201304L`
- `__cpp_lib_type_identity == 201806L`
- `__cpp_lib_type_trait_variable_templates == 201510L`
- `__cpp_lib_uncaught_exceptions == 201411L`
- `__cpp_lib_unordered_map_try_emplace == 201411L`
- `__cpp_lib_unreachable == 202202L`
- `__cpp_lib_unwrap_ref == 201811L`
- `__cpp_lib_variant == 202306L`
- `__cpp_lib_void_t == 201411L`

Visible libc++-unimplemented negative checks are:

- `__cpp_lib_senders == 202406L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_smart_ptr_owner_equality == 202306L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_spanstream == 202106L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_stacktrace == 202011L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_submdspan == 202306L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_text_encoding == 202306L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_to_chars == 202306L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_to_string == 202306L` for non-libc++ implementations, but must be absent in libc++.
- `__cpp_lib_tuple_like == 202311L` for non-libc++ implementations, but must be absent in libc++.

## Control Flow

All behavior is compile-time preprocessor control flow:

- Plain feature checks use a two-step pattern: `#ifndef MACRO` emits an error when the macro is missing, then `#if MACRO != VALUE` emits an error when the value is stale or wrong.
- Thread-dependent checks are wrapped in `#if !defined(_LIBCPP_VERSION) || _LIBCPP_HAS_THREADS`. In the positive branch the macro must exist with the expected value; in the `#else` branch the same macro must not be defined.
- Experimental syncstream uses the analogous guard `!defined(_LIBCPP_VERSION) || _LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM`.
- Unimplemented-in-libc++ entries use `#if !defined(_LIBCPP_VERSION)`: non-libc++ implementations are expected to expose the Standard macro, while libc++ must not expose it until the feature is implemented.
- The chunk terminates the surrounding C++26 conditional at line 8292, so all checks in this slice only participate when `TEST_STD_VER > 23`.

The `#error` directives are the only failure mechanism. A successful compile means `<version>`'s macro definitions match this generated expectation matrix for the active configuration.

## State

There is no mutable runtime state. The relevant state is the preprocessor environment:

- `TEST_STD_VER` selects the dialect branch and is defined by the libc++ test support header included earlier in the file.
- `_LIBCPP_VERSION` distinguishes libc++ from other standard library implementations when the test suite is run in cross-implementation mode.
- `_LIBCPP_HAS_THREADS` controls whether thread-backed macros such as scoped locks, semaphores, and shared mutexes are expected in libc++.
- `_LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM` controls whether libc++ exposes `__cpp_lib_syncbuf`.
- The set of `__cpp_lib_*` macros comes from the included `<version>` header.

The expected values are generated from libc++'s feature-test macro registry in `utils/generate_feature_test_macro_components.py`, not computed in this test file.

## Dependencies

This chunk depends on earlier file setup:

- `<version>` must be included before these checks so the feature-test macros are visible.
- `"test_macros.h"` must provide `TEST_STD_VER` and libc++ configuration macros used by the conditional matrix.
- The outer `#elif TEST_STD_VER > 23` branch starts before this chunk at line 6271 and is closed here at line 8292.
- The file is generated by `generate_feature_test_macro_components.py`; edits to expected macro values should be made in the generator metadata rather than manually in this compile test.

Feature availability also depends on the corresponding libc++ headers and implementation configuration. For example, the generator records `__cpp_lib_saturation_arithmetic`, `__cpp_lib_span_at`, and `__cpp_lib_string_subview` as C++26 implemented entries, while `__cpp_lib_senders`, `__cpp_lib_text_encoding`, and `__cpp_lib_tuple_like` are still marked unimplemented for libc++ in the visible generator metadata.

## Risks

- The chunk starts inside a `__cpp_lib_result_of_sfinae` value check. A standalone parser of only this slice would see an unmatched-looking `#error`/`#endif` pair unless it incorporates the previous chunk.
- This is generated code. Manual edits to this file risk being overwritten or diverging from per-header feature-test macro tests such as `numeric.version.compile.pass.cpp`, `span.version.compile.pass.cpp`, `string.version.compile.pass.cpp`, and `string_view.version.compile.pass.cpp`.
- The C++26 values are sensitive to active WG21 paper status and libc++ implementation status. Examples in this range include recently dated values such as `__cpp_lib_saturation_arithmetic == 202603L` and `__cpp_lib_string_subview == 202506L`.
- The negative libc++ checks are intentional for unimplemented features. Defining one of those macros in `<version>` before the actual feature and its per-header tests are ready would make this test fail for libc++.
- Configuration guards must match the `<version>` header's guards. If `_LIBCPP_HAS_THREADS` or `_LIBCPP_HAS_EXPERIMENTAL_SYNCSTREAM` behavior changes in headers without regenerating this test, no-threads or no-syncstream configurations can fail even when normal C++26 builds pass.
- Because this is a compile-only test, it validates macro presence and numeric values only. It does not prove that the named library feature is functionally implemented beyond what is implied by the macro policy.

## Unresolved Cross-Chunk References

- The opening of the `__cpp_lib_result_of_sfinae` value check is in the previous chunk; this chunk only contains its `#error` line and closing `#endif`.
- The start of the C++26 dialect branch (`#elif TEST_STD_VER > 23`) and all earlier C++26 feature macros from `__cpp_lib_adaptor_iterator_pair_constructor` through `__cpp_lib_result_of_sfinae` are outside this chunk.
- File-level includes, generated-file warning, and the earlier C++03/C++11/C++14/C++17/C++20/C++23 branches are outside this chunk and are needed for a complete per-file report.
- The actual macro definitions in `sources/llvm-project/libcxx/include/version` and `sources/llvm-project/libcxx/include/__cxx03/version` are outside this chunk; this test only asserts their externally visible behavior.
- The authoritative feature metadata and implementation/unimplemented flags live in `sources/llvm-project/libcxx/utils/generate_feature_test_macro_components.py`; this chunk reflects generated output from that source rather than being the primary specification.
