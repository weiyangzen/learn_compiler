# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-expr.h

## Purpose
`rust-hir-expr.h` is the main declaration header for Rust HIR expression nodes in GCC's Rust frontend. It defines the expression class hierarchy, from small leaf nodes such as `LiteralExpr` through compound forms such as array, tuple, struct, closure, block, control-flow, range, async, and inline-assembly expressions. The file acts as the semantic shape of expression HIR after parsing but before later analysis or code generation.

## Important APIs/Data Structures
The file centers on inheritance from `Expr`, `ExprWithoutBlock`, and `ExprWithBlock`. `ExprWithBlock` standardizes the "with block" branch of the hierarchy and forwards cloning through `clone_expr_with_block_impl`. `OperatorExpr` provides a reusable base for unary and binary operators by storing the main or left operand, while subclasses such as `BorrowExpr`, `DereferenceExpr`, `NegationExpr`, `ArithmeticOrLogicalExpr`, `ComparisonExpr`, `LazyBooleanExpr`, `TypeCastExpr`, `AssignmentExpr`, and `CompoundAssignmentExpr` add operator-specific state.

Container-like helpers include `ArrayElems`, `StructExprField`, `ClosureParam`, `MatchArm`, and `MatchCase`, which factor substructures out of larger nodes. Rich expression families are declared for literal/grouped values, arrays and tuples, struct construction, calls and method calls, field access, blocks and anonymous constants, loops and conditionals, `match`, `await`, async blocks, and inline assembly (`InlineAsm`, `LlvmInlineAsm`, operand/register helpers). Most classes expose `to_string`, `accept_vis`, location accessors, cloning hooks, and direct accessors for child nodes.

## Control Flow
This header is declarative, so its control flow is structural rather than algorithmic. Construction flow generally starts with a node-specific constructor capturing `Analysis::NodeMapping`, `location_t`, attributes, and owned child expressions/types/patterns. Traversal flow is delegated to visitors via overloaded `accept_vis` methods for `HIRFullVisitor` and, for expression nodes, `HIRExpressionVisitor`. Copy flow is standardized through covariant clone implementations and deep-copy copy constructors or assignment operators on nodes that own `unique_ptr` children.

Several node families imply later evaluator or lowering control flow. Examples are `IfExpr` and `IfExprConseqElse`, loop nodes (`LoopExpr`, `WhileLoopExpr`, `WhileLetLoopExpr`), `BreakExpr`/`ContinueExpr`, `MatchExpr`, and lazy boolean operators that encode short-circuit semantics in the HIR shape. Inline assembly nodes also encode operand metadata that later stages must interpret carefully.

## Dependencies
The file includes `rust-ast.h`, `rust-hir-expr-abstract.h`, `rust-hir-literal.h`, `rust-hir-bound.h`, `rust-hir-attrs.h`, `rust-expr.h`, `rust-hir-map.h`, `rust-mapping-common.h`, and `rust-common.h`. That dependency set shows that expression HIR sits at the junction of parsed AST attributes, shared Rust frontend enums/operators, mapping metadata, lifetime/bound support, and visitor infrastructure.

## Integration Points
`LiteralExpr` integrates with `HIR::Literal` from `rust-hir-literal.h`. Block-bearing nodes depend on statement/block types declared elsewhere and are pulled together by umbrella headers such as `rust-hir-full.h`. Visitor entry points tie these expressions into whole-HIR traversals. `Analysis::NodeMapping` on nearly every node is the main identity bridge into name resolution, type checking, or HIR maps. The presence of path, type, pattern, and assembly-related subnodes shows this file is the expression-facing side of most other HIR subsystems.

## Risks
The file is very large and highly coupled, so interface changes can ripple widely. Many classes own deep `unique_ptr` trees, which makes clone correctness and copy-assignment hygiene critical. The repeated covariant clone pattern reduces boilerplate but also spreads ownership-sensitive code across many classes. Some APIs expose mutable references to children directly, which simplifies rewrites but increases the chance of invalid intermediate states.

The operator hierarchy also compresses semantically different behaviors into shared bases. That is pragmatic, but later passes must not assume identical evaluation or overload behavior across all subclasses. Inline assembly and offset-related nodes are especially risk-prone because they encode target-sensitive semantics in a mostly structural header.

## Test/Build Signals
The file is header-only in the listed subset and contains no direct tests. Its strongest build signal is breadth: it declares nearly the entire expression HIR surface, so many translation units likely depend on it transitively. The consistent include guard, visitor hooks, `to_string` methods, and clone APIs suggest it is expected to compile cleanly as a foundational interface. Assertions such as `rust_assert` in some accessors indicate the code relies on debug/runtime checks rather than type-level enforcement for certain invariants.
