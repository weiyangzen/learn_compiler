# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-item.h

## Purpose
This header declares the lowerers for top-level AST items and simple paths.

## Important APIs/Data Structures
`ASTLoweringItem` exposes `translate(AST::Item&)` and visitor overrides for modules, aliases, structs, enums, unions, constants, statics, functions, impls, traits, extern blocks, macro definitions, and extern-crate items. `ASTLoweringSimplePath` exposes `translate(const AST::SimplePath&)` plus `lower` overloads for segments and whole paths.

## Control Flow
The intended lowering flow is one item at a time through the visitor, with `ASTLoweringSimplePath` serving as a side helper for path-only constructs that do not need the full expression or type path lowering machinery.

## Dependencies
The header depends only on `rust-ast-lower-base.h`, inheriting shared mapping and helper functionality from the common lowering base.

## Integration Points
Item lowering is consumed by module lowering, statement lowering for item statements, and the broader crate-level AST-to-HIR resolver. Simple-path lowering supports places where a minimal path representation is needed in HIR.

## Risks
Because this header is the declaration point for most item categories, AST evolution here tends to have wide impact. Missing visitor coverage usually cascades into fatal base-class behavior or null item results.

## Test/Build Signals
All item-lowering integration tests validate this interface. Path-specific tests are smaller but still important for correct node-to-hir mapping on simple paths.
