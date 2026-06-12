# Research: sources/gcc/gcc/rust/resolve/rust-immutable-name-resolution-context.h

## Purpose
This header declares the immutable wrapper around `NameResolutionContext` that later compiler phases can use after resolution is complete.

## Important APIs/Data Structures
- `ImmutableNameResolutionContext::init(...)` and `get()` static accessors.
- `resolver() const` for exposing the underlying `NameResolutionContext`.
- Private stored reference `const NameResolutionContext &ctx`.

## Control Flow
The class formalizes a two-stage lifecycle: initialize once with a finished mutable context, then read through a globally accessible immutable wrapper for the rest of compilation.

## Dependencies
It depends directly on the full `NameResolutionContext` declarations.

## Integration Points
The wrapper is a boundary object between resolver construction code and downstream consumers such as type checking or later analyses that should not mutate namespace stacks or usage maps.

## Risks
This API hides lifetime constraints behind a singleton facade. The stored reference must outlive all readers, so ownership has to be managed by the caller rather than by the wrapper.

## Test/Build Signals
This is a small declaration-only interface. There are no inline guards beyond what the implementation asserts at runtime.
