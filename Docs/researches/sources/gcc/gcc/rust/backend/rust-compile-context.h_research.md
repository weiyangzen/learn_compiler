# Research: sources/gcc/gcc/rust/backend/rust-compile-context.h

## Purpose
This header defines `Compile::Context`, the shared mutable state for Rust backend lowering. It stores type caches, compiled declarations, block/function/loop/closure stacks, proc-macro collection state, and the final lists of global definitions to emit to GCC.

## Important APIs/Data Structures
- `fncontext` records the current function declaration, return-address slot, and TyTy return type.
- `CustomDeriveInfo` stores metadata collected from `#[proc_macro_derive]` functions.
- `Context` exposes caches for compiled variables, functions, constants, labels, closure bindings, monomorphized functions, and compiled GCC type variants.
- Key APIs include `push_block`/`pop_block`, `push_fn`/`pop_fn`, `insert_*` and `lookup_*` methods for declarations, loop-context helpers, closure-context helpers, `mangle_item`, and `write_to_backend`.

## Control Flow
- `Context` is a singleton accessed through `Context::get()`.
- Lowering passes push and pop scopes, function contexts, const contexts, loop labels, and closure bindings as they descend through HIR.
- Compiled declarations accumulate in in-memory maps during lowering and are later flushed via `write_to_backend()`.

## Dependencies
- Includes HIR mapping/type-check infrastructure, backend abstraction headers, mangling, GCC tree wrappers, and immutable name-resolution context support.
- Uses `TyTy::FnType`, `TyTy::ClosureType`, `Bvariable`, and GCC `tree` nodes pervasively.

## Integration Points
- Every backend lowering class shares this context.
- The context is the bridge between Rust semantic analysis results and emitted GCC global definitions.
- Proc-macro collection APIs feed later crate-level metadata generation.

## Risks
- This class is a global mutable singleton with many stacks and caches, so stale state or push/pop mismatches can corrupt unrelated lowering paths.
- Several lookups rely on exact HirId/DefId identity and monomorphized type equality; mistakes here can produce duplicate or missing declarations.
- Public direct mutation methods make the state machine flexible but not strongly encapsulated.

## Test/Build Signals
- Many APIs rely on `rust_assert` preconditions, so invalid state is expected to surface as immediate assertion failures.
- Because most backend units depend on this type, regressions tend to appear broadly rather than in isolated tests.
- `write_to_backend()` is the terminal integration point: if collected declarations are wrong, failures appear during later GCC processing or linkage.
