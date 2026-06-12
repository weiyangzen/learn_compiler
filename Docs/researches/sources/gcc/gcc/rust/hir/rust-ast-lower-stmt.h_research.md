# Research: sources/gcc/gcc/rust/hir/rust-ast-lower-stmt.h

## Purpose
This header declares the statement-level lowering visitor.

## Important APIs/Data Structures
`ASTLoweringStmt` exposes `translate(AST::Stmt*, bool *terminated)` and visitors for expression statements, `let` statements, empty statements, item statements such as functions and types, extern blocks, macro definitions, traits, impls, and statics. Internal state holds the current `HIR::Stmt*` and a termination flag.

## Control Flow
Like other lowering visitors, statement lowering is single-node and visitor based. The termination out-parameter lets block lowering know whether the statement’s trailing expression ends control flow.

## Dependencies
The header includes only the shared lowering base.

## Integration Points
`ASTLoweringBlock` uses this class to materialize statement lists. It is also the convergence point where expression and item lowerers are reused for statement-position constructs.

## Risks
Because Rust allows item declarations in statement position, the visitor surface is broader than a typical statement lowerer. Callers need to handle the possibility of null results when statements like macro definitions do not become concrete HIR statements.

## Test/Build Signals
Block and statement tests indirectly validate this interface. Missing visitor support generally appears as null statements or fatal base-class behavior.
