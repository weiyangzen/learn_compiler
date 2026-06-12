# Research: sources/gcc/gcc/rust/resolve/rust-immutable-name-resolution-context.cc

## Purpose
This file implements a minimal singleton wrapper that exposes a finished `NameResolutionContext` through an immutable global interface.

## Important APIs/Data Structures
- Static process-global `ImmutableNameResolutionContext *instance`.
- `init(const NameResolutionContext&)`: one-time initializer.
- `get()`: accessor that asserts initialization happened.
- `resolver() const`: returns the stored `NameResolutionContext` reference.

## Control Flow
The first caller runs `init(...)`, which asserts that no instance exists, allocates the wrapper, and stores a reference to the finished mutable context. Later consumers call `get()` and then `resolver()` to read from that frozen context.

## Dependencies
The file only depends directly on its own header, which in turn depends on `rust-name-resolution-context.h`.

## Integration Points
This wrapper is meant for later passes such as type checking that should read resolution results without mutating the resolver state. It bridges the mutable construction phase and the read-only consumption phase.

## Risks
The singleton is heap-allocated and never torn down, which is acceptable for compiler-lifetime state but still deliberate leakage. The API also assumes strict initialization ordering; calling `get()` before `init()` aborts via `rust_assert`.

## Test/Build Signals
The implementation is tiny and assertion-based. There are no local tests or thread-safety provisions, so practical validation is integration-level.
