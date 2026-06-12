# Research: sources/gcc/gcc/rust/hir/rust-ast-lower.h

## Purpose
Declares the top-level crate lowering entry point and a small set of shared lowering helpers used across the Rust AST-to-HIR conversion pipeline.

## Important APIs/Data Structures
- `bool struct_field_name_exists(std::vector<HIR::StructField>&, HIR::StructField&)`: declared helper for duplicate field-name validation.
- `Visibility translate_visibility(const AST::Visibility&)`: public interface for converting AST visibility into HIR visibility.
- `class ASTLowering`:
  - `static std::unique_ptr<HIR::Crate> Resolve(AST::Crate&)`;
  - private constructor `ASTLowering(AST::Crate&)`;
  - private `go()` method that performs the actual crate traversal.
- The class stores only `AST::Crate& astCrate`, emphasizing that orchestration state lives mostly in subordinate lowerers and global mappings.

## Control Flow
- Users of this header call `ASTLowering::Resolve(...)`; the rest of the lowering object lifecycle is intentionally hidden.
- `go()` is private, which constrains call order and ensures setup cannot be bypassed.
- The helper declarations signal that visibility lowering and field-name checks are intended to be shared utilities rather than per-class methods.

## Dependencies
- Includes `rust-system.h`, `rust-ast-full-decls.h`, and `rust-hir-full-decls.h` to keep this orchestration header relatively lightweight while still exposing AST/HIR handle types.

## Integration Points
- Imported by code that wants a fully lowered `HIR::Crate` from an `AST::Crate`.
- Acts as the public face of the lowering subsystem, while item/expression/type-specific headers remain internal detail.
- The visibility function bridges parsed item modifiers to the HIR item tree.

## Risks
- The header gives no ownership or failure-policy commentary beyond return types, so callers must know that null subordinate item results are possible and are filtered by the implementation.
- `struct_field_name_exists` is declared here but implemented elsewhere, which can obscure where duplicate-field diagnostics originate during maintenance.

## Test/Build Signals
- Build integration signal is simple: if crate lowering is wired correctly, other frontend stages can depend only on this header for entry.
- The use of forward/full declarations suggests compile-time dependency control matters; include regressions would show up as build breakage rather than runtime issues.
- Functional validation is mostly indirect through successful `HIR::Crate` construction in `rust-ast-lower.cc`.
