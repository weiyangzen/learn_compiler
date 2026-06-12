# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-type.h

## Purpose
Declares the visitor classes responsible for lowering Rust AST type syntax into HIR. The header is the type-lowering contract used by the rest of the lowering pipeline.

## Important APIs/Data Structures
- `class ASTLowerTypePath`: lowers segmented type paths and stores an intermediate `HIR::TypePathSegment*`.
- `class ASTLowerQualifiedPathInType`: specialization for qualified type paths, reusing segment lowering from `ASTLowerTypePath`.
- `class ASTLoweringType`: main dispatcher for `AST::Type` variants with flags controlling lifetime defaulting and `impl Trait` legality.
- `class ASTLowerGenericParam`: lowers `AST::GenericParam` subclasses into `HIR::GenericParam`.
- `class ASTLoweringTypeBounds`: lowers `AST::TypeParamBound` into `HIR::TypeParamBound`.
- `class ASTLowerWhereClauseItem`: lowers `AST::WhereClauseItem` into HIR form.
- Each class follows the same pattern: a static `translate(...)` entry point plus overridden `visit(...)` methods for concrete AST node types.

## Control Flow
- Callers never instantiate these classes directly; they invoke a static `translate(...)`, which internally drives visitor dispatch and returns the stored `translated` node.
- `ASTLoweringType` exposes per-node visit methods for every supported type form, so AST visitation is the dispatch mechanism instead of `switch` logic in callers.
- The constructor for `ASTLoweringType` is private, forcing configuration (`default_to_static_lifetime`, `impl_trait_allowed`) to enter through `translate(...)`.
- The protected `using ...::visit` declarations intentionally preserve base overload visibility so derived visitor overrides do not hide helper visit methods from `ASTLoweringBase`.

## Dependencies
- Includes `rust-ast-lower-base.h` for shared lowering utilities and mappings access.
- Includes `rust-ast-lower-expr.h` because type lowering sometimes needs expression lowering, such as array sizes and const-generic defaults.
- Includes `rust-hir-path.h` and `rust-type.h` for the HIR/AST type declarations referenced in signatures.

## Integration Points
- This header is pulled into crate/item/expression/block lowering code whenever type lowering is needed.
- The declarations mirror HIR tree abstractions such as `HIR::Type`, `HIR::TypePath`, `HIR::GenericParam`, `HIR::TypeParamBound`, and `HIR::WhereClauseItem`, making it a narrow interface between the AST layer and the HIR tree layer.
- Diagnostic helper `emit_impl_trait_error(location_t)` exposes the one explicit context-sensitive validation hook declared here.

## Risks
- All `translate(...)` methods return raw pointers, so ownership discipline lives outside the type system and depends on immediate wrapping in `std::unique_ptr`.
- The header exposes many override points but no shared postcondition comments beyond naming conventions; correctness relies on the implementation consistently filling `translated`.
- `translated_segment` in `ASTLowerTypePath` is mutable cross-visit state, which is easy to misuse if new segment kinds are added without resetting it.

## Test/Build Signals
- Build-time signal is strong visitor coupling: if AST adds a new type node and this header is not updated, override mismatches or missing handling will surface quickly.
- The separation of `impl_trait_allowed` and `default_to_static_lifetime` signals that tests should exercise the same AST type in multiple enclosing contexts.
- Since the header wires declarations only, verification depends on implementation behavior in `rust-ast-lower-type.cc` and on successful inclusion by other lowering units.
