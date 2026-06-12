# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-expr-abstract.h

## Purpose
Declares the abstract base hierarchy for HIR expressions. It establishes common metadata storage, expression taxonomy, visitor entry points, and clone contracts for both block and non-block expressions.

## Important APIs/Data Structures
- `class Expr : public Node, virtual public FullVisitable`
  - owns `AST::AttrVec outer_attrs` and `Analysis::NodeMapping mappings`
  - declares `enum BlockType { WITH_BLOCK, WITHOUT_BLOCK }`
  - declares `enum class ExprType` covering all supported expression families
  - exposes `clone_expr()`, `to_string()`, `to_debug_string()`, `get_locus()`, `get_mappings()`, `get_block_expr_type()`, `get_expression_type()`, and `accept_vis(HIRExpressionVisitor&)`
- `class ExprWithoutBlock : public Expr`
  - refines clone behavior with `clone_expr_without_block()`
  - fixes `get_block_expr_type()` to `WITHOUT_BLOCK`
- `class PathExpr : public ExprWithoutBlock`
  - convenience base for path-like expressions
  - `replace_outer_attrs(AST::AttrVec)`
  - fixed `ExprType::Path`
- Protected constructors force derived classes to initialize mappings and attributes consistently.

## Control Flow
- Concrete expression classes derive from `Expr` or `ExprWithoutBlock` and implement the pure virtual hooks.
- Cloning is two-tiered:
  - callers use `clone_expr()` through the abstract base;
  - `ExprWithoutBlock` subclasses can additionally expose `clone_expr_without_block()` without duplicating logic in each derived class.
- Visitor dispatch is split:
  - `FullVisitable` support for whole-tree visitors;
  - dedicated `HIRExpressionVisitor` for expression-focused passes.
- `replace_outer_attrs(...)` on `PathExpr` is a post-construction mutation hook used when path expressions need outer attributes adjusted after creation.

## Dependencies
- Includes AST definitions for attributes, `rust-hir-visitable.h` for visitor interfaces, and `rust-hir-node.h` for the shared HIR `Node` base.

## Integration Points
- Implemented concretely across `rust-hir-expr.h` and `rust-hir-expr.cc`.
- Populated by lowering code throughout `rust-ast-lower.cc` and expression-specific lowerers.
- Consumed by dumping, semantic analysis, and any pass that needs mapping-based source identity or expression category checks.
- `ExprType` is the shared discriminator used by downstream logic to separate operator, path, block, async, inline asm, and other expression families.

## Risks
- The `ExprType` enum is a central manual taxonomy; when new expression kinds are added, forgetting to extend it can create mismatches between runtime semantics and static classification.
- `to_string()` is only non-pure virtual, which means some derived classes may inherit a weak default representation unless they override it.
- The hierarchy uses raw virtual clone hooks and multiple visitor interfaces, which increases maintenance cost compared with a simpler sum type.
- `PathExpr::replace_outer_attrs(...)` introduces mutability after construction, so callers must understand when attribute replacement is semantically safe.

## Test/Build Signals
- Strong build signal: adding a new expression class usually requires touching this taxonomy, visitor interfaces, and implementation files together.
- Cloning and visitor dispatch are core behavioral contracts; regression tests should exercise them through base-class pointers, not only concrete types.
- `to_debug_string()` appends mapping information, making it a convenient signal for tests that care about identity preservation after lowering or cloning.
