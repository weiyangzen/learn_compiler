# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-extern.h

## Purpose
This header implements lowering for items inside `extern` blocks.

## Important APIs/Data Structures
`ASTLoweringExternItem::translate` returns `HIR::ExternalItem*` and registers it against a parent extern-block HIR id. The class lowers `AST::ExternalStaticItem`, `AST::Function`, and `AST::ExternalTypeItem` into `HIR::ExternalStaticItem`, `HIR::ExternalFunctionItem`, and `HIR::ExternalTypeItem`. It uses `HIR::NamedFunctionParam`, `HIR::WhereClause`, generic parameters, mutability flags, and `Analysis::NodeMapping`.

## Control Flow
Visitor methods allocate a node mapping, lower visibility and types, lower generic params and named parameters for extern functions, then build the corresponding HIR node. The function visitor explicitly skips `self` and variadic marker parameters when materializing named arguments and derives wildcard parameter names as `_`.

## Dependencies
The header depends on the lowering base, type lowering, the general lowering umbrella, and HIR forward declarations.

## Integration Points
`ASTLoweringBase::lower_extern_block` delegates each non-stripped extern item to this class. The resulting HIR nodes are registered both in the extern block and in location mappings for later analysis.

## Risks
Extern-function lowering assumes parameter patterns are either identifiers or wildcards and asserts that invariant. Where-clause handling is stubbed to an empty clause, which is structurally simple but may lag language support. Semantic restrictions for extern items therefore partly live here.

## Test/Build Signals
Tests for `extern` functions, extern statics, extern opaque types, generic extern declarations, and variadic declarations cover this header. Assertion failures would indicate upstream parser/AST changes in parameter forms.
