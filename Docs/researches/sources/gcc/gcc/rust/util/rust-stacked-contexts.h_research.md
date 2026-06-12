# Research: sources/gcc/gcc/rust/util/rust-stacked-contexts.h

## Purpose
This header implements a small stack utility for nested compiler contexts such as unsafe scopes, where a simple boolean would fail under nesting.

## Important APIs/data structures
- `template <typename T> class StackedContexts`
- Operations:
  - `enter(T value)`
  - `T exit()`
  - `const T &peek() const`
  - `T &peek()`
  - `bool is_in_context() const`
- Internal state: `std::vector<T> stack`.

## Control flow
- `enter` pushes a new context value.
- `exit` asserts non-emptiness, returns the last value, and pops it.
- `peek` asserts non-emptiness and returns the top value by reference.
- `is_in_context` is a simple emptiness check.

## Dependencies
- Includes `rust-system.h`.

## Integration points
- Suitable for nested semantic states such as unsafe blocks, loop contexts, async contexts, or other re-entrant compiler modes.
- The large comment gives the unsafe-block example explicitly, so this abstraction is intended for semantic analysis rather than general containers.

## Risks
- There is no RAII guard object, so unmatched `enter`/`exit` calls remain a caller responsibility.
- Returning `T` by value from `exit` can be costly for heavyweight context payloads.

## Test/build signals
- No dedicated tests are present.
- Assertions guard misuse in checking-enabled builds.
