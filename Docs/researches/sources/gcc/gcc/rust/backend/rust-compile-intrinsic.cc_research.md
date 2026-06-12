# Research: sources/gcc/gcc/rust/backend/rust-compile-intrinsic.cc

## Purpose
This file resolves Rust intrinsic declarations into GCC builtins or synthesized handler-generated declarations. It is the backend entrypoint for `extern "rust-intrinsic"` support.

## Important APIs/Data Structures
- `generic_intrinsics` is a static map from intrinsic names to `handlers::HandlerBuilder` factories.
- `Intrinsics::compile(TyTy::FnType*)` is the main implementation.
- The file aliases `Values::Intrinsics` as `IValue` to reference canonical intrinsic names.

## Control Flow
- Assert that the function ABI is `INTRINSIC`.
- Query `BuiltinsContext` first; if a direct GCC builtin exists, return it immediately.
- Otherwise look up the intrinsic name in `generic_intrinsics` and invoke the corresponding handler builder with the current context and function type.
- If neither path matches, emit `E0093` and return `error_mark_node`.

## Dependencies
- Depends on `rust-builtins.h`, `rust-intrinsic-handlers.h`, `rust-intrinsic-values.h`, diagnostics, and the shared compile context.
- Uses GCC `tree` nodes as the representation of the resulting callable declaration.

## Integration Points
- Called from external-function lowering for intrinsic ABI items.
- Sits at the boundary between intrinsic syntax in the Rust frontend and low-level builtin/handler implementations elsewhere in the backend.

## Risks
- Intrinsic coverage is table-driven and therefore only as complete as the builtin map plus handler map.
- Returning raw builtins versus synthesized handlers means behavior can diverge across intrinsic families.
- Unsupported intrinsics fail at compile time, which is correct but can still surprise users when frontend parsing/type-checking succeeded.

## Test/Build Signals
- The implementation emits Rust error `E0093` for unknown intrinsics.
- The large static map of generic handlers is a practical coverage checklist for intrinsic support.
- Integration tests need to exercise both direct-builtin and synthetic-handler paths.
