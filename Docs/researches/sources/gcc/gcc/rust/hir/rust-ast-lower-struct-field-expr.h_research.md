# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-struct-field-expr.h

## Purpose
This header declares the helper lowerer for struct-expression fields in expression position.

## Important APIs/Data Structures
`ASTLowerStructExprField::translate` lowers one `AST::StructExprField` and returns `HIR::StructExprField*`. The class provides visitors for identifier-value fields, index-value fields, and shorthand identifier fields. It registers the produced field with `Analysis::Mappings` and stores source locations.

## Control Flow
The API is a focused single-node translator: construct the visitor, visit the concrete field variant, assert a translated result exists, then register the field in HIR mappings before returning it.

## Dependencies
The header depends on diagnostics and the shared lowering base.

## Integration Points
`ASTLoweringExpr::visit(AST::StructExprStructFields&)` delegates each field in a struct literal to this helper, keeping struct-expression lowering separate from field-shape lowering.

## Risks
Because the implementation is inline-declared-only here, it relies on separate definitions staying aligned with the visitor list. Field mapping is inserted eagerly, so incorrect field lowering would affect diagnostics and downstream name/type analysis.

## Test/Build Signals
Struct-literal tests with named fields, shorthand fields, tuple-index fields, and source-location-sensitive diagnostics are the practical checks for this helper.
