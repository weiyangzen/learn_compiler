# Research: sources/gcc/gcc/rust/expand/rust-derive-debug.cc

## Purpose
Provides the current builtin `#[derive(Debug)]` implementation, which is explicitly a stub rather than a full formatter generator.

## Important APIs/Data Structures
- `go(Item&)`: entry point with visitor dispatch.
- `stub_debug_fn()`: builds a `fmt(&self, _fmt: &mut core::fmt::Formatter) -> core::fmt::Result` method that always returns `Ok(())`.
- `stub_derive_impl(...)`: wraps that method in an impl of `core::fmt::Debug`.
- `expanded`: generated impl item.

## Control Flow
`go` visits the item and expects one of the `visit_*` methods to fill `expanded`. For structs, tuple structs, and enums, the visitor calls `stub_derive_impl`. That helper creates the one stub method, adds a `Debug` bound to generic parameters through `setup_impl_generics`, and builds a trait impl. For unions, the file emits `rust_error_at` and does not generate an impl.

## Dependencies
- `rust-derive-debug.h`, `rust-ast.h`, `rust-hir-map.h`, and `rust-system.h`.
- Uses builder helpers for params, reference types, paths, blocks, and functions.

## Integration Points
- `rust-derive.cc` dispatches to this file and warns that `derive(Debug)` is incomplete before calling into it.
- The generated method signature is meant to satisfy the `core::fmt::Debug` trait interface used in later lowering and type checking.

## Risks
- Behavior is intentionally incorrect for real formatting: all values format as success without writing anything.
- Union handling emits an error but does not obviously populate `expanded`; if callers ever ignore the diagnostic path, downstream assertions could fail.

## Test/Build Signals
- A user-visible warning in `rust-derive.cc` announces incomplete support.
- This file emits a hard error for unions.
- `rust_assert(expanded)` in `go` is the immediate internal signal that each successful path must synthesize an impl.
