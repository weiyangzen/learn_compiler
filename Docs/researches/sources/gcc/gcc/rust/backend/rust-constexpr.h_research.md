# Research: sources/gcc/gcc/rust/backend/rust-constexpr.h

## Purpose
This header is the minimal public interface for the Rust constexpr subsystem implemented in `rust-constexpr.cc`. It exposes the entry points needed by other Rust/GCC backend code to fold expressions to compile-time constants and to register constexpr-capable function bodies for later evaluation.

## Important APIs and Data Structures
- `extern tree fold_expr(tree)`: public folding API. Callers pass a GCC `tree` expression and receive the constant-folded `tree` result produced by the constexpr evaluator.
- `extern void maybe_save_constexpr_fundef(tree fun)`: public registration API for saving a function definition into the constexpr function-definition table.
- The only concrete shared data type in the header is GCC’s `tree`, introduced by including `tree.h`.
- There are no structs, enums, or classes declared here; all internal state (`constexpr_ctx`, `constexpr_global_ctx`, `rust_constexpr_fundef`, caches) remains private to the implementation file.

## Control Flow
- The header itself contains no executable logic. Its control-flow role is architectural: other Rust backend/frontend units include this file, then call `fold_expr` when they need constant evaluation and `maybe_save_constexpr_fundef` when a function body should become available to the constexpr evaluator.
- Because only declarations are exposed, all recursion, caching, diagnostics, and expression interpretation remain encapsulated in `rust-constexpr.cc`.

## Dependencies
- Includes `rust-system.h`, which likely centralizes platform/compiler setup macros for Rust frontend files.
- Includes `tree.h`, which provides the GCC `tree` IR type used by both exported functions.
- Namespaces `Rust::Compile` define the linkage contract expected by the Rust backend codebase.

## Integration Points
- Any source in the Rust frontend/backend that constructs or manipulates GCC `tree` expressions can include this header to request constexpr folding through `fold_expr`.
- Function-definition lowering code can include this header and call `maybe_save_constexpr_fundef` once a function’s `DECL_SAVED_TREE` and related metadata are in place.
- The narrow interface is deliberate: it hides GCC constexpr-port internals and reduces coupling to the implementation details in `rust-constexpr.cc`.

## Risks
- The interface is intentionally thin, which keeps coupling low but also means callers have very little semantic guidance. There are no comments documenting preconditions, ownership expectations, or failure behavior beyond the function names.
- `fold_expr` returns a raw `tree` with no explicit status channel in the signature. Any non-constant, overflow, or diagnostic behavior is therefore implicit and must be inferred from the implementation.
- Because the header exposes only two functions while `rust-constexpr.cc` defines many related helpers, external users may reach for internal semantics without a stable contract if they start including the `.cc` indirectly or duplicating logic elsewhere.

## Test/Build Signals
- The include guard `RUST_CONSTEXPR` shows this is a conventional GCC header intended for repeated inclusion in compiler builds.
- The dependency surface is small (`rust-system.h`, `tree.h`), which is a positive build signal: most constexpr complexity is hidden in the implementation unit.
- There are no inline tests, static assertions, or compile-time checks in the header itself; validation depends on successful compilation/linking against `rust-constexpr.cc` and higher-level Rust constant-evaluation tests.
