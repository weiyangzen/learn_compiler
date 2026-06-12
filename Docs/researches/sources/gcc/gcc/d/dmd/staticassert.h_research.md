# Research: sources/gcc/gcc/d/dmd/staticassert.h

## Purpose
Defines the AST node for `static assert`, including the asserted expression and optional message expressions.

## Important APIs/data structures
`StaticAssert` derives from `Dsymbol`, stores `Expression *exp` and `Expressions *msg`, and exposes `syntaxCopy`, `kind`, and `accept`.

## Control flow
Parsing creates the node, template/mixin duplication uses `syntaxCopy`, and semantic analysis later evaluates `exp` and optional messages at compile time to decide whether compilation should continue.

## Dependencies
Depends on `dsymbol.h` and forward-declares `Expression`.

## Integration points
`statement.h` wraps it in `StaticAssertStatement` for statement position use. `visitor.h` includes it in the traversal hierarchy, so both declaration-level and statement-level passes can inspect it uniformly.

## Risks
The node itself is simple, but it represents a compile-time fatal boundary. Mis-evaluation or incorrect message propagation would directly degrade diagnostics quality.

## Test/build signals
Signals include correct compile-time acceptance/rejection and expected static-assert messaging in both declaration and statement contexts.
