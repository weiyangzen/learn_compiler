# Research: sources/ccache/unittest/test_util_expected.cpp

## Purpose
This file verifies adapters that bridge `tl::expected` values to exception-based error handling.

## Important APIs/data structures
- `util::value_or_throw<Exception>`.
- `util::throw_on_error<Exception>`.
- `tl::expected<T, E>` for both value and `void` specializations.
- Local `TestException` used to validate message propagation.

## Control flow
The suite checks both const-reference and move-based extraction, with and without prefix strings added to the error message. It also covers `expected<void, E>` to ensure the void-specialized helper throws only on error.

## Dependencies
It depends on `ccache/util/expected.hpp`, `tl/expected.hpp`, doctest, and standard exception/memory/string support.

## Integration points
These helpers are widely useful at boundaries where filesystem or utility code returns `expected` but higher layers want `core::Error`-style exceptions. The `TestContext` implementation in `testutil.cpp` already uses these adapters.

## Risks
Coverage is narrow but semantically important: subtle template regressions or message-formatting changes would surface here. It does not test non-string error payloads beyond `const char*`.

## Test/build signals
The suite is a compact signal that ccache’s `expected`-to-exception adapters still preserve values, moves, and error messages correctly.
