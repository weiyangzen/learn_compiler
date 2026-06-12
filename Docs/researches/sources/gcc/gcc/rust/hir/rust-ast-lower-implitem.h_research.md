# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-implitem.h

## Purpose
This header declares the lowering visitors for associated items in impl and trait contexts.

## Important APIs/Data Structures
`ASTLowerImplItem` exposes `translate(AST::AssociatedItem&, HirId)` and visitors for `AST::TypeAlias`, `AST::ConstantItem`, and `AST::Function`. It stores both the produced `HIR::ImplItem*` and an `HIR::Item*` cast used for shared attribute handling and def-id mapping. `ASTLowerTraitItem` exposes `translate(AST::AssociatedItem&)` and visitors for trait functions, associated consts, and associated types.

## Control Flow
The interface mirrors the rest of the lowering framework: static entry points create a visitor, dispatch by AST subtype, then return a single lowered HIR node with registration handled in the implementation file.

## Dependencies
The only direct include is the shared lowering base, with concrete HIR item types coming in through implementation dependencies.

## Integration Points
These visitors are called from impl-block and trait item lowering in `rust-ast-lower-item.cc`, making them the dedicated bridge from associated-item ASTs to HIR trait/impl contents.

## Risks
The need for both `translated` and `item_cast` in impl-item lowering shows that associated items reuse ordinary HIR item structures under the hood, which can be subtle. Any mismatch between wrapper registration and underlying item mappings would surface downstream.

## Test/Build Signals
Build coverage comes from impl and trait lowering integration tests. Cases involving outer attributes, `self` parameters, and associated types are especially relevant to the declared API.
