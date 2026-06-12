# Research: sources/gcc/gcc/d/dmd/visitor.h

## Purpose
Defines the central visitor interfaces over the D front-end AST: a parse-time/default visitor, a full visitor with additional concrete-node coverage, and a stoppable variant.

## Important APIs/data structures
`ParseTimeVisitor` declares broad `visit` overloads for top-level categories and then default upcasting implementations for nearly every concrete AST node kind across declarations, statements, types, expressions, template parameters, conditions, and initializers. `Visitor` extends it with more concrete node coverage. `StoppableVisitor` adds a `stop` flag.

## Control flow
AST nodes call `accept`, which dispatches to the most specific overload available. If a visitor does not override a concrete method, the default implementation climbs the inheritance chain. This lets passes specialize only the nodes they care about while preserving total AST coverage.

## Dependencies
Depends only on `root/dsystem.h` and `root/dcompat.h`, using forward declarations for the entire AST surface.

## Integration points
Every `accept` method in this subset points here. `imports.cc` and `expr.cc` both define concrete visitors (`ImportVisitor`, `ExprVisitor`) against this interface.

## Risks
The visitor table is very large and must track the AST hierarchy exactly. Missing or incorrectly chained overloads can cause a pass to silently handle a node as a more generic base, which is especially dangerous for codegen visitors.

## Test/build signals
Signals include successful traversal over all AST kinds and correct node-specific behavior in specialized passes such as import tree construction and expression lowering.
