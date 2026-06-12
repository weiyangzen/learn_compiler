# Research: sources/cargo/src/cargo/macros.rs

## Purpose
`macros.rs` provides a small internal debugging convenience: a macro for compact `Debug` implementations that hide fields equal to a chosen default value set.

## Important APIs/Data Structures
- `compact_debug!` expands to an `impl fmt::Debug` for a named struct.
- `DisplayAsDebug<T>` is a wrapper that renders a `Display` value through the `Debug` formatter so the macro can print shorthand text like `..Default::default()`.

## Control Flow
The macro-generated `fmt` implementation destructures the target struct, compares each field against the provided default value, and only includes fields that differ. If any field matches the default, it appends a synthetic `..` field whose value is the caller-provided default name rendered via `DisplayAsDebug`. The generated pattern is exhaustive, so adding a new field to the struct forces the debug implementation to update at compile time.

## Dependencies
The file only depends on `std::fmt` and on its own `DisplayAsDebug` wrapper.

## Integration Points
`lib.rs` imports this module with `#[macro_use]`, making `compact_debug!` available across Cargo internals. It is purely an authoring aid for human-readable debug output and has no runtime policy beyond formatting.

## Risks
The macro assumes the compared struct fields implement `PartialEq` and that the default expression yields a value with the same field set. Because it omits equal fields, debug output is intentionally lossy; that is good for readability but risky if someone expects a full state dump while debugging.

## Test/Build Signals
There are no local tests. The macro's exhaustive destructuring means many mistakes fail at compile time when a target struct changes shape, which is the main safety signal here.
