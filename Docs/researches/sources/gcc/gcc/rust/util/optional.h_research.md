# Research: sources/gcc/gcc/rust/util/optional.h

## Purpose
This file vendors `tl::optional`, a pre-`std::optional` implementation used across the Rust frontend to represent optional values in a C++11-compatible way. It also extends the baseline abstraction with functional-style helpers such as `and_then`, `map`, `transform`, `or_else`, `map_or`, `map_or_else`, `conjunction`, `disjunction`, and `take`.

## Important APIs/data structures
- `tl::optional<T>` stores a value plus a `m_has_value` state bit through layered storage/operation base classes.
- `tl::optional<T&>` specializes the type as a nullable reference wrapper backed by `T *`.
- Tags and helpers: `tl::nullopt_t`, `tl::nullopt`, `tl::in_place_t`, `tl::in_place`, and `tl::monostate`.
- Internal traits in `tl::detail` emulate newer standard library facilities: `invoke`, `invoke_result_t`, `conjunction`, `is_optional`, swappability traits, and SFINAE gates used to control constructors and assignments.
- Factory and integration helpers: `make_optional`, comparison operators, `swap`, and `std::hash<tl::optional<T>>`.

## Control flow
- The file first selects compiler-compatibility paths with macros for older GCC/MSVC releases, then builds trait shims and storage helpers around those constraints.
- `optional<T>` construction and assignment route through base classes that separate destruction, copy/move construction, and copy/move assignment so trivial operations stay trivial when the payload type allows it.
- Value-presence checks guard most operations: `and_then` and `map` invoke callbacks only when `has_value()` is true; `or_else` invokes fallbacks only when empty; `value()` and dereference operators assume presence and end in `gcc_unreachable()` when violated.
- `optional_map_impl` centralizes callback mapping and returns either `optional<Ret>` or `optional<monostate>` for `void` callbacks.
- The `optional<T&>` specialization replaces object lifetime management with pointer rebinding, so `reset()` nulls the pointer instead of destroying storage.

## Dependencies
- Includes `rust-system.h` for frontend assertion/unreachable macros and the standard-library umbrella used in this codebase.
- Relies heavily on standard type traits, `std::forward`, placement new, and ADL swap detection.
- It is self-contained aside from compiler macros and does not depend on Rust frontend AST/HIR types.

## Integration points
- The Rust utility layer uses `tl::optional` pervasively for lookup results, parse helpers, and “maybe present” compiler metadata, including files in this same batch such as `rust-attributes.h`, `rust-hir-map.h`, `rust-lang-item.h`, and `rust-punycode.h`.
- Because the interface intentionally mirrors `std::optional` plus extra combinators, it shapes error-handling and lookup APIs across the frontend.
- `optional<T&>` matters for registry classes that return references out of internal maps without copying.

## Risks
- `value()` and dereference operators do not produce a recoverable diagnostic; misuse falls into assertions or `gcc_unreachable()`.
- The implementation is intentionally complex because it preserves triviality and C++11 compatibility; changes here can alter ABI, exception guarantees, or generated code in subtle ways.
- The reference specialization can easily outlive its referent if callers store returned optionals longer than the underlying map/vector entry.
- Compiler-version workarounds mean behavior can diverge across toolchains, especially around constexpr support and trait detection.

## Test/build signals
- The file advertises upstream version macros `1.1.0` and is clearly vendored rather than handwritten for gccrs.
- There is no local selftest block in this header; confidence comes from widespread use and from successful builds of users throughout the Rust frontend.
- Any build failures here would likely surface broadly through template instantiation errors in unrelated files, so regressions tend to have high blast radius.
