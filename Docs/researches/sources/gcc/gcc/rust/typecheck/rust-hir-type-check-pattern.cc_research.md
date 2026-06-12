# Research: sources/gcc/gcc/rust/typecheck/rust-hir-type-check-pattern.cc

## Purpose
`rust-hir-type-check-pattern.cc` implements pattern typing for match arms, let bindings, function parameters, tuple/struct destructuring, range/literal/slice patterns, and closure parameter inference. It ensures patterns are structurally compatible with the parent type and installs pattern-local type information into the shared context.

## Important APIs/Data Structures
- `TypeCheckPattern::Resolve(HIR::Pattern&, TyTy::BaseType*)` is the main entry point and inserts the resolved type into `TypeCheckContext`.
- Pattern visitors cover path, tuple-struct, struct, wildcard, tuple, literal, range, identifier, reference, slice, alt, and qualified path forms.
- Helper routines include `typecheck_range_pattern_bound` and `emit_pattern_size_error`.
- The code relies heavily on `TyTy::ADTType`, `TyTy::VariantDef`, `TyTy::StructFieldType`, tuple/array/slice/reference TyTy nodes, and variant-definition mappings previously stored in context.
- `ClosureParamInfer` provides a second visitor whose purpose is inferring closure parameter patterns without an external parent type.

## Control Flow
`Resolve` creates a resolver with the parent type, visits the pattern, and stores the result type against the pattern mapping. Individual pattern forms then enforce structure:
- path patterns resolve through `TypeCheckExpr`, then verify they name only constants, unit structs, or unit variants;
- tuple-struct and struct patterns resolve the ADT path, choose the correct variant, verify tuple-vs-struct form, check arity or named-field coverage, and recursively type child patterns against each field type;
- tuple patterns require a tuple parent, compare counts including rest patterns, and build a tuple result from child pattern refs;
- literal and range patterns resolve constituent types and unify against the parent;
- identifier/reference/wildcard patterns either forward the parent type, wrap it in a reference type, or recurse through subpatterns;
- slice patterns support arrays, slices, and references to slices, including compile-time length checks for fixed arrays;
- alt patterns compute a local least-upper-bound approximation by unifying all branch pattern types.

The implementation prefers continuing after some shape errors so nested subpatterns still get types and produce better secondary diagnostics.

## Dependencies
- HIR pattern nodes from `rust-hir-pattern.h`.
- Expression typing for path-like pattern components from `rust-hir-type-check-expr.h`.
- Utility routines such as `resolve_literal` and `unify_site` from `rust-type-util.h` and the base layer.
- Name resolution and context state from `rust-immutable-name-resolution-context.h` and `TypeCheckContext`.
- GCC tree utilities (`tree.h`) for array-length constant handling.

## Integration Points
`TypeCheckStmt`, item/function resolution, impl-item resolution, and trait-item resolution all use this file to assign types to bindings and destructuring parameters. Its outputs populate context entries consumed later by expression checking and code generation.

## Risks
- Pattern typing depends on earlier path resolution having installed enum variant mappings correctly; if that metadata is missing, enum pattern diagnostics degrade quickly.
- Qualified path patterns are explicitly unsupported and emit `rust_sorry_at`, leaving a known language gap.
- Array/slice handling uses compile-time constant extraction through GCC trees; failures there can produce frontend-specific error behavior that differs from simpler TyTy-only logic.
- The implementation has many Rust-version-specific diagnostics (`E0532`, `E0164`, `E0023`, `E0026`, `E0027`, `E0527`, `E0528`, `E0769`), so semantic drift against rustc would be visible here first.

## Test/Build Signals
This file is rich in diagnostic codes and fix-it hints, which strongly suggests broad testsuite coverage for destructuring mismatches, invalid fields, tuple arity, slice lengths, and variant-form errors. It also contains comments comparing emitted diagnostics with specific rustc versions, showing deliberate compatibility tracking.
