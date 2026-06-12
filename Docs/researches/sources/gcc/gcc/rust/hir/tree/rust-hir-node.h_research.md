# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-node.h

## Purpose
`rust-hir-node.h` defines the most minimal common base for the Rust HIR object model. Its role is to provide a single discriminating interface for broad HIR downcasting across major node categories.

## Important APIs/Data Structures
The sole class is `HIR::Node`. Its key API is the `BaseKind` enum and the pure virtual `get_hir_kind()`. `BaseKind` partitions the HIR into coarse categories: `EXTERNAL`, `TRAIT_ITEM`, `VIS_ITEM`, `ITEM`, `IMPL`, `TYPE`, `STMT`, `EXPR`, and `PATTERN`. That makes `Node` less about shared data and more about shared runtime categorization.

## Control Flow
The file enables control flow in consumers by giving them a first-stage dispatch mechanism. Code that only has a `Node*` can query `get_hir_kind()` and then branch into more specific handling or safe downcasts. The comments make that explicit by citing the `Item*` to `VisItem*` example.

## Dependencies
There are effectively no dependencies beyond namespace scope and the include guard. This is intentionally the lightest possible common base, which helps it sit at the bottom of the HIR dependency graph.

## Integration Points
Every major HIR family that participates in generic handling can derive, directly or indirectly, from `Node`. The `BaseKind` values align with the major class families declared in other HIR headers such as items, expressions, patterns, types, trait items, and external items. Visitor code and ad hoc downcast-heavy logic both depend on this file's category contract being stable.

## Risks
A coarse enum-based runtime kind system is simple, but it can become brittle if the class hierarchy grows and the enum is not kept in sync. It also supports only category-level discrimination, not full concrete-type identification, so downstream code still needs care when performing second-stage casts. Because `get_hir_kind()` is non-const, callers holding const nodes may need extra work or lose const-correctness.

## Test/Build Signals
There is no executable logic or direct test content here. The build signal is structural: this file must remain extremely stable because it is suitable for widespread inclusion and underpins generic HIR dispatch. Any mismatch between enum values and derived-class overrides would be caught only indirectly through compiler behavior or compile failures elsewhere.
