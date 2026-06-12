# Research: sources/gcc/gcc/rust/backend/rust-compile-intrinsic.h

## Purpose
This header declares `Intrinsics`, the helper that compiles Rust intrinsic function declarations into backend callable entities.

## Important APIs/Data Structures
- `Intrinsics(Context*)` stores the shared compile context.
- `tree compile(TyTy::FnType*)` is the sole public API and returns a GCC declaration or builtin tree for the intrinsic.

## Control Flow
- Callers create an `Intrinsics` helper on demand and ask it to compile a resolved intrinsic function type.
- The implementation decides whether the intrinsic maps to a GCC builtin or to a synthesized handler.

## Dependencies
- Includes `rust-compile-context.h` and `langhooks.h`.
- Uses TyTy function types, GCC `tree`, and backend compile context state.

## Integration Points
- `CompileExternItem` delegates `extern "rust-intrinsic"` functions here.
- The implementation connects Rust intrinsic names to either `BuiltinsContext` or dedicated intrinsic handler builders.

## Risks
- The API assumes the caller has already resolved the intrinsic to a valid `TyTy::FnType` with `ABI::INTRINSIC`.
- Coverage depends entirely on the builtin map and generic handler table maintained elsewhere.

## Test/Build Signals
- Any unsupported intrinsic will surface at compile time through the implementation’s diagnostic path rather than link-time failure.
