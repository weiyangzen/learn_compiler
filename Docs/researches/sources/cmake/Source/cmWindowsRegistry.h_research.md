# Research: sources/cmake/Source/cmWindowsRegistry.h

## Purpose
Declares CMake’s Windows-registry abstraction, including logical registry-view selection and supported value-type filtering.

## Important APIs/Data Structures
- `enum class View` models logical and explicit registry views: `Both`, `Target`, `Host`, `Reg64_32`, `Reg32_64`, `Reg32`, and `Reg64`.
- `enum class ValueType` plus `ValueTypeSet` define which registry data types a caller accepts.
- Public methods are `ToView`, `FromView`, `ReadValue`, `GetValueNames`, `GetSubKeys`, `ExpandExpression`, and `GetLastError`.
- Static sets `AllTypes` and `SimpleTypes` provide common type filters.

## Control Flow
The API is built around optional-return queries that either produce a value/list or `nullopt` while exposing a diagnostic string through `GetLastError`. Overloads of `ReadValue` support default-value lookup and named-value lookup with an optional separator for multi-string handling.

## Dependencies
- `cm/optional`, `cm/string_view`, and `cmext/enum_set` for the public API.
- Forward declaration of `cmMakefile`, needed by the constructor.
- Private Windows-only fields for target-pointer size and supported type set.

## Integration Points
The constructor accepts a `cmMakefile&`, allowing registry queries to respect the active target architecture rather than only the host. Consumers can also constrain acceptable registry types at construction time.

## Risks
The API exposes platform-neutral declarations for a platform-specific service, so non-Windows behavior must be learned from the implementation. `GetLastError` is stateful and shared across queries, which can surprise callers if they cache it or query concurrently.

## Test/Build Signals
Compile-time coverage depends on the Windows-only private members being consistently guarded. Public API tests should focus on string-to-view conversion, type filtering, and error propagation contract.
