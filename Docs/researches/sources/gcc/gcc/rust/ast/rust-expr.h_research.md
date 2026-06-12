# Research: sources/gcc/gcc/rust/ast/rust-expr.h

## Purpose

This header is the main declaration surface for Rust expression AST nodes in the GCC Rust frontend. It defines the expression class hierarchy, ownership and cloning conventions, node identity fields, attribute storage, and the concrete node types used to represent literals, operators, containers, control-flow expressions, loops, async/await constructs, matches, and related expression-adjacent helper types.

Within the subset relevant to the listed files, it is especially important because `ExpressionYeast` depends on the `Expr::Kind` taxonomy and on loop nodes deriving from `BaseLoopExpr`.

## Important APIs/Data Structures

### Core hierarchy and identity

- `class ExprWithBlock : public Expr`
  Abstract base for expressions whose primary payload is block-structured. It standardizes `clone_expr_with_block()` and marks such nodes as not being `ExprWithoutBlock`.
- `LoopLabel`
  Stores a `Lifetime`, source `location_t`, and a freshly assigned `NodeId` from `Analysis::Mappings`.
- Widespread `get_locus()`, `get_expr_kind()`, `accept_vis(ASTVisitor &)`, `mark_for_strip()`, and `clone_*()` methods
  These form the core polymorphic API expected by visitors and rewrite passes.

### Ownership and cloning pattern

The file consistently stores child nodes in `std::unique_ptr` and implements deep-copy semantics manually in copy constructors and assignment operators. Most concrete nodes provide a covariant `clone_expr_without_block_impl()` or `clone_expr_with_block_impl()` so callers can clone through base pointers.

### Representative expression families

- Literal and attribute/meta helpers:
  - `LiteralExpr`
  - `AttrInputLiteral`
  - `AttrInputExpr`
  - `MetaItemLitExpr`
  - `MetaItemPathExpr`
- Operator family:
  - `OperatorExpr`
  - `BorrowExpr`
  - `DereferenceExpr`
  - `ErrorPropagationExpr`
  - `NegationExpr`
  - `ArithmeticOrLogicalExpr`
  - `ComparisonExpr`
  - `LazyBooleanExpr`
- Aggregate/value construction:
  - `TupleExpr`
  - `TupleIndexExpr`
  - `StructExpr`, `StructExprStruct`, `StructExprStructFields`, `StructExprStructBase`
  - `StructExprField*` variants
  - `CallExpr`
  - `MethodCallExpr`
- Block and control-flow:
  - `BlockExpr`
  - `IfExpr`, `IfExprConseqElse`
  - `IfLetExpr`, `IfLetExprConseqElse`
  - `MatchArm`, `MatchCase`, `MatchExpr`
  - `ContinueExpr`, `BreakExpr`, `ReturnExpr`
  - `TryBlockExpr`, `UnsafeBlockExpr`, `ConstBlock`, `AnonConst`
- Async and loop constructs:
  - `AwaitExpr`
  - `AsyncBlockExpr`
  - `BaseLoopExpr`
  - `LoopExpr`
  - `WhileLoopExpr`
  - `WhileLetLoopExpr`
  - `ForLoopExpr`

### Data fields that matter for integration

- `outer_attrs` and, on some nodes, `inner_attrs`
  Attribute attachment is pervasive and mutable.
- `NodeId` assignment through `Analysis::Mappings::get().get_next_node_id()`
  Several helper/value objects participate in frontend identity mapping.
- `tl::optional`
  Used for optional labels, tail expressions, const payload states, and some control-flow subexpressions.

## Control Flow

This is a declaration header, so its control flow is structural rather than algorithmic. The important operational model is:

1. The parser constructs concrete `Expr` subclasses with owned children in `std::unique_ptr`.
2. Visitors traverse them via `accept_vis(...)` and node-specific child accessors.
3. Rewriters such as `ExpressionYeast` branch on `get_expr_kind()` and, for loops, on `BaseLoopExpr::get_loop_kind()`.
4. Nodes can be copied or rewritten through `clone_expr()`/`clone_expr_with_block()` and mutable child pointer getters.
5. Invalid or stripped nodes are represented by class-specific error states:
   - null child pointers
   - boolean strip flags
   - error-valued literals or paths

For the desugaring path specifically:

- `ErrorPropagationExpr` exposes `Expr::Kind::ErrorPropagation`
- `TryBlockExpr` exposes `Expr::Kind::Try`
- `BaseLoopExpr` exposes `Expr::Kind::Loop`
- `ForLoopExpr` returns `BaseLoopExpr::Kind::For`
- `WhileLetLoopExpr` returns `BaseLoopExpr::Kind::WhileLet`

That tag structure is what allows `rust-expression-yeast.cc` to dispatch desugars without depending on parser-only context.

## Dependencies

- `optional.h`
- `rust-ast.h`
- `rust-common.h`
- `rust-path.h`
- `rust-macro.h`
- `rust-operators.h`

The header also depends on many types declared through those includes, including:

- `ASTVisitor`
- `Attribute`
- `Literal`
- `Pattern`
- `Stmt`
- `PathInExpression`
- `SimplePath`
- `Identifier`
- `Lifetime`
- `NodeId`
- `location_t`
- `Analysis::Mappings`

Because it is monolithic and template-light but type-dense, it acts as a major dependency hub for the frontend AST layer.

## Integration Points

- Visitor integration:
  Every concrete node declares `accept_vis(ASTVisitor &)`, making this file the backbone of AST traversal.
- Rewrite integration:
  Mutable `std::unique_ptr` child accessors are the mechanism used by in-place rewrite passes.
- Node identity integration:
  `NodeId` allocation ties expression-adjacent nodes into semantic mapping infrastructure.
- Desugar integration:
  `Expr::Kind` and `BaseLoopExpr::Kind` tags are consumed directly by `ExpressionYeast`.
- Later semantic/lowering integration:
  Fields such as `CallExpr::fndeclRef`, patterns on `if let`/`while let`/`for`, and match arm structures provide hooks for later resolution and lowering stages.

## Risks

- The header is extremely large and mixes many unrelated expression families, which increases rebuild scope and makes local invariants harder to audit.
- Many copy-assignment operators call `reserve(other.size())` and then `push_back(...)` without clearing the destination vector first. In classes such as `TupleExpr`, `StructExprStructFields`, `CallExpr`, and `BlockExpr`, repeated assignment can accumulate stale children instead of replacing them.
- `CallExpr` declares `Function *fndeclRef;` without constructor initialization in the shown constructor path, leaving semantic linkage state potentially indeterminate until another phase fills it.
- `ConstBlock operator=(const ConstBlock &other)` returns by value instead of by reference, which is atypical for assignment operators and can lead to unnecessary copies or surprising chaining behavior.
- The file itself contains repeated comments like `TODO: this mutable getter seems really dodgy`, accurately signaling that many APIs expose internal vectors or `unique_ptr` references directly. That makes it easy for later passes to violate invariants.
- Error-state conventions are inconsistent across classes: some use null pointers, some booleans, some error sentinels. That complicates generic handling.
- Loop/control-flow nodes depend on callers respecting subtype-specific invariants. For example, a `Loop`-kind expression is expected to be a `BaseLoopExpr` for desugaring code to cast safely.

## Test/Build Signals

- The file is rich in structural seams that support focused AST tests: clone fidelity, `mark_for_strip()` behavior, visitor reachability, and kind-tag correctness for each major node family.
- The many hand-written copy constructors and assignment operators are a strong signal that copy/assignment regression tests are needed, especially for vectors of `unique_ptr`.
- `Analysis::Mappings::get().get_next_node_id()` calls indicate that deterministic node-id behavior may matter to downstream analyses and should be covered by integration tests.
- There are numerous TODO comments around mutable getters and representation choices, which suggests active design churn and a need for build coverage across downstream consumers whenever this header changes.
- Since this header feeds desugaring dispatch, any change to `Expr::Kind`, `BaseLoopExpr::Kind`, or loop node inheritance should be treated as build- and behavior-sensitive even if the header still compiles.
