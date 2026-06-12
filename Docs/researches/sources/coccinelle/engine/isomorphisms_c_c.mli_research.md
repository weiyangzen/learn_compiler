# Research: sources/coccinelle/engine/isomorphisms_c_c.mli

## Purpose
This interface reserves a public API for AST isomorphism checks over expressions, statements, and types. It advertises capability that the implementation has not yet realized.

## Important APIs/Data Structures
- `val iso_e_e : Ast_c.expression -> Ast_c.expression -> bool`
- `val iso_st_st : Ast_c.statement -> Ast_c.statement -> bool`
- `val iso_t_t : Ast_c.fullType -> Ast_c.fullType -> bool`

## Control Flow
The signature implies pure boolean comparisons with no side effects or auxiliary context. There is no way to report why two terms are considered non-isomorphic.

## Dependencies
The interface depends directly on `Ast_c` types, tying it to the concrete parsed C representation.

## Integration Points
Any matching or constraint subsystem wanting equality modulo AST isomorphisms would target this surface. In practice, users need to treat it as aspirational until the implementation stops raising `Todo`.

## Risks
The mismatch between the strong public signature and the stub implementation is the central risk. Importers can compile successfully and still hit immediate runtime failure.

## Test/Build Signals
Signature-only build checks are weak here. Meaningful validation would require explicit runtime tests over known equivalent AST pairs.
