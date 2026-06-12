# Research: sources/gcc/gcc/rust/backend/rust-intrinsic-handlers.h

## Purpose
This header declares the Rust backend intrinsic handler interface. It exposes the public entry points and builder factories used elsewhere in the backend to map recognized intrinsic names to code-generation routines implemented in `rust-intrinsic-handlers.cc`.

## Important APIs/data structures
- `enum class Prefetch { Read, Write }`: small policy enum used to distinguish read vs write prefetch lowering.
- `namespace handlers::inner`: declares lower-level helpers that accept extra policy parameters directly:
  - arithmetic families such as `wrapping_op`, `op_with_overflow`, `unchecked_op`
  - atomic families `atomic_store`, `atomic_load`
  - memory/control helpers `copy`, `expect`, `try_handler`
- `using HandlerBuilder = std::function<tree (Context *, TyTy::FnType *)>`: the key abstraction for delayed intrinsic handler construction.
- Public exported handlers:
  - direct handlers such as `rotate_left`, `offset`, `sizeof_handler`, `transmute`, `uninit`, `assume`, `discriminant_value`, `variant_count`, `bswap_handler`, `ctlz_handler`, `cttz_handler`, `prefetch_*`, and `sorry`
  - factory functions returning `HandlerBuilder` for parameterized intrinsics such as `wrapping_op`, `atomic_store/load`, `unchecked_op`, `copy`, `expect`, and `try_handler`.

## Control flow
This header does not contain executable control flow beyond declarations, but it defines the layering used by the implementation:
1. Callers choose either a fixed handler function or a `HandlerBuilder` factory.
2. Builder factories capture configuration such as `tree_code`, memory ordering, overlap policy, branch likelihood, or try-handler ABI flavor.
3. The resulting callable is later invoked with `Context*` and `TyTy::FnType*` to emit the intrinsic body.

## Dependencies
- Includes `rust-compile-context.h`, which brings in the `Context` type and the `tree`/`TyTy` types required by the function signatures.
- Uses `std::function`, so the include chain must provide standard functional support.

## Integration points
- Serves as the contract between intrinsic dispatch code and the implementation file.
- Encodes which handlers are intended for external use versus which are only helper-level `inner` routines.
- Couples intrinsic lowering to GCC tree codes (`tree_code`) and Rust type-check results (`TyTy::FnType`).

## Risks
- The header exposes both `inner::*` declarations and public wrappers, so callers could bypass the intended factory layer if conventions are not followed.
- Several declarations use similar names in both `inner` and outer namespaces (`wrapping_op`, `copy`, `expect`, `try_handler`, `unchecked_op`), which raises the chance of accidental ambiguity or misuse during maintenance.
- The interface shape assumes every intrinsic lowering returns a `tree` function declaration or `error_mark_node`; no richer error transport is available at the boundary.

## Test/build signals
- The header’s main build signal is compile-time linkage consistency with `rust-intrinsic-handlers.cc`.
- Any dispatcher tests that instantiate `HandlerBuilder` and invoke the returned callable effectively exercise this contract.
- Namespace and overload structure here is important for successful compilation; missing definitions or signature drift would surface as link or type errors rather than runtime failures.
