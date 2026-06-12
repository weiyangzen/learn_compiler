# Research: sources/gcc/gcc/rust/util/expected.h

## Purpose
This header vendors and adapts TartanLlama's `tl::expected` implementation for GCC Rust. It provides an `expected<T, E>` sum type with monadic helpers and broad compiler-compatibility workarounds, allowing code to return either a value or an error without exceptions-only control flow.

## Important APIs/Data Structures
- `tl::unexpected<E>`: wrapper for error payloads.
- `tl::expected<T, E>`: main result carrier.
  - State queries: `has_value()`, `operator bool()`.
  - Value/error access: `value()`, `error()`, `operator->`, `operator*`, `value_or()`.
  - Construction paths: default, `in_place`, `unexpect`, converting constructors from values, `unexpected`, or other `expected<U, G>`.
  - Mutation/swap: assignment operators, `emplace(...)`, `swap(...)`.
  - Functional helpers: `and_then`, `map`/`transform`, `map_error`/`transform_error`, `or_else`.
- `tl::bad_expected_access<E>`: exception type thrown by `value()` when exceptions are enabled and the object holds an error.
- Key internal scaffolding in `tl::detail`:
  - trait aliases and compiler workarounds,
  - `invoke` and `invoke_result` compatibility helpers,
  - `expected_storage_base`: union-based storage with destructor specialization for trivial/nontrivial `T` and `E`, including `void` specializations,
  - `expected_operations_base`: construction, destruction, assignment primitives,
  - layered bases controlling triviality and deletion of copy/move/default special members.

## Control Flow
The implementation is layered:
1. Preprocessor feature detection selects compiler-specific workarounds.
2. `expected_storage_base` chooses the correct storage/destructor strategy for `T`, `E`, and `void`.
3. `expected_operations_base` provides low-level state transitions between value and error forms.
4. Additional base layers conditionally preserve trivial copy/move/destructor/default-constructor properties or delete unsupported special members.
5. `expected<T, E>` exposes the public API, forwarding to the base layers.
6. Functional helpers (`and_then_impl`, `expected_map_impl`, `map_error_impl`, `or_else_impl`) branch on `has_value()` and either invoke a callback or propagate the stored error.

Error handling path:
- With exceptions enabled, `value()` throws `bad_expected_access<E>` on error.
- Without exceptions, `detail::throw_exception` falls back to `gcc_unreachable()`.

## Dependencies
- `rust-system.h`: project umbrella header, also used for `gcc_unreachable`.
- Standard library facilities assumed transitively through that environment: type traits, utility, exception, initializer lists, vectors, `mem_fn`, etc.
- The implementation is self-contained after the environment header.

## Integration Points
- General-purpose utility for parser, analyzer, type-checker, or codegen subsystems that need explicit success/error returns.
- Monadic helpers allow compositional pipelines while preserving frontend-specific error types.
- `expected<void, E>` specialization supports operations that only signal success or failure.
- Comparison and `swap` overloads make it usable inside containers and generic algorithms, subject to `T`/`E` capabilities.

## Risks
- This is a large compatibility-focused template header; compile errors can be difficult to diagnose because behavior depends on compiler version macros and subtle SFINAE constraints.
- The no-exceptions path turns invalid `value()` access into `gcc_unreachable()`, which is harsher than a recoverable runtime error.
- Union-based manual lifetime management is correct only if all constructor/destructor state transitions remain consistent; bugs here would be severe and hard to localize.
- Different overload sets for C++11/C++14 and old GCC versions increase maintenance cost.
- The implementation returns and forwards values aggressively; misuse with expensive or move-sensitive types can have surprising behavior if callers assume copy elision or trivial moves.

## Test/Build Signals
- Include guard is `TL_EXPECTED_HPP`; version macros are `1.1.0`.
- The file contains extensive conditional code paths for GCC 4.9/5.x, MSVC 2015, and exceptions/no-exceptions builds, so build coverage across toolchains matters.
- The presence of many `static_assert`s and trait-gated overloads means template-instantiation tests are likely important.
- Functional helpers and `void` specializations suggest tests should cover:
  - value and error propagation,
  - conversion between `expected` types,
  - monadic chaining,
  - exception and no-exception access behavior,
  - swap and assignment across mixed states.
