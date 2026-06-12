# Research: sources/ccache/src/third_party/tl-expected/tl/expected.hpp

## Purpose
This vendored header provides `tl::expected`, `tl::unexpected`, and supporting helpers as a pre-standard `std::expected`-style result type for ccache code. It wraps either a success value `T` or an error payload `E` and adds monadic helpers such as `and_then`, `map`, `map_error`, and `or_else`.

## Important APIs/Data Structures
- `tl::unexpected<E>` stores an error object and exposes `value()` accessors plus relational operators and `make_unexpected`.
- `tl::bad_expected_access<E>` is the exception thrown by `value()` when the object holds an error and exceptions are enabled.
- `tl::expected<T, E>` is the main tagged union wrapper. Key APIs are constructors from values or `unexpected`, `has_value`, `operator bool`, `value`, `error`, `value_or`, `emplace`, `swap`, and pointer/dereference operators.
- Internal storage is layered through `detail::expected_storage_base`, `expected_operations_base`, and several trait-driven bases that selectively enable trivial copy/move/destruct semantics depending on `T` and `E`.
- Compatibility macros such as `TL_EXPECTED_EXCEPTIONS_ENABLED`, `TL_EXPECTED_GCC49`, `TL_EXPECTED_NODISCARD`, and the trait aliases in `detail` adapt behavior for older GCC/MSVC/libc++ combinations.

## Control Flow
The header first defines portability macros and fallback type-trait utilities, then builds `unexpected` and the internal storage/assignment bases. `expected<T, E>` composes those bases, using `m_has_val` to decide whether the active union member is `m_val` or `m_unexpect`. Operations such as assignment, `emplace`, and `swap` branch on both current and incoming state to preserve the active member and, where possible, strong exception guarantees. The monadic helpers delegate to `detail::*_impl` functions that either invoke the supplied callable on the success path or propagate/transform the error path without invoking it.

## Dependencies
The header depends only on the C++ standard library headers it includes directly: `<exception>`, `<functional>`, `<type_traits>`, and `<utility>`, with optional `<cassert>` when constexpr assertions are usable. It does not include ccache-specific headers, which keeps it reusable as a third-party utility.

## Integration Points
ccache can use this type anywhere it wants explicit success/error transport without exceptions, especially for utilities and higher-level orchestration that chain operations with `TRY`-style patterns. The `expected<void, E>` specialization behavior and the monadic helpers are particularly useful for command-style flows and filesystem/process helpers. Since the file is vendored, project code implicitly depends on this exact API surface and its compiler workarounds.

## Risks
This is a large template header with extensive SFINAE and compiler-version branching, so regressions are likely if the vendored copy is modified casually. Behavior differs when exceptions are disabled because `value()` terminates instead of throwing. The internal union lifetime management is careful but complex; bugs here would manifest as subtle move/copy/destructor issues. Compatibility branches for old GCC/MSVC versions may also be under-tested on modern toolchains.

## Test/Build Signals
There is no build logic in this header itself, but its behavior is exercised indirectly anywhere ccache uses `tl::expected`. The unit test list in `sources/ccache/unittest/CMakeLists.txt` includes `test_util_expected.cpp`, which is a direct signal that this dependency is validated in the ccache unittest target. Successful compilation across multiple toolchains is also a meaningful signal because the header is heavily template- and compiler-feature-dependent.
