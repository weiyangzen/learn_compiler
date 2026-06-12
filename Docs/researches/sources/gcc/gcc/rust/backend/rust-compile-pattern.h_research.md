# Research: sources/gcc/gcc/rust/backend/rust-compile-pattern.h

## Purpose
Declares the backend pattern-compilation helpers used to convert typed HIR patterns into GCC trees, binding maps, and `let` initialization statements.

## Important APIs/Data Structures
- `CompilePatternCheckExpr` derives from `HIRCompileBase` and `HIR::HIRPatternVisitor`.
- `CompilePatternBindings` derives from the same base and visitor, but its `Compile` entry point is side-effect oriented.
- `CompilePatternLet` packages pattern-based `let` initialization and tracks `init_expr`, source type, and right-hand-side locus.
- Shared state across the classes is `Context *ctx` from `HIRCompileBase` and an active `match_scrutinee_expr` or `init_expr`.

## Control Flow
- Each class exposes a static `Compile(...)` factory-style entry that constructs a short-lived visitor and dispatches `pattern.accept_vis(...)`.
- `CompilePatternCheckExpr` promises a resulting `tree check_expr`; wildcard patterns explicitly produce `boolean_true_node`.
- `CompilePatternBindings` has empty visitors for non-binding pattern forms and helper methods for struct-field access recursion.
- `CompilePatternLet` documents the unsupported cases directly in visitor bodies via `rust_sorry_at`, making the supported surface area explicit at declaration time.

## Dependencies
- Depends on `rust-compile-base.h` for `HIRCompileBase`.
- Depends on `rust-hir-pattern.h`, `rust-hir-visitor.h`, and `rust-tyty.h` for pattern classes and typed pattern metadata.
- Requires GCC `tree` and `location_t` definitions through the included backend headers.

## Integration Points
- Consumers include statement compilation and match lowering, which can call the three `Compile` entry points without owning visitor state.
- `CompilePatternBindings` is the bridge between pattern structure and later path resolution, because it stores binding trees in `Context`.
- `CompilePatternLet` is specifically paired with variable declaration setup from `CompileVarDecl`.

## Risks
- The header exposes a broad visitor interface but only some pattern kinds are actually implemented in the `.cc`; the rest intentionally diagnose or no-op.
- Because these visitors operate over already-typed HIR, any future pattern form additions require synchronized changes here and in type/layout code.
- Empty visitor overrides can hide accidental unsupported paths if callers assume every pattern kind performs work.

## Test/Build Signals
- The clear split between boolean checks, binding extraction, and `let` initialization suggests tests should exercise each pass independently.
- Build failures from this header are likely to come from visitor signature drift when HIR pattern classes change.
