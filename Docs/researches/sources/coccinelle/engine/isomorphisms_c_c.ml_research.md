# Research: sources/coccinelle/engine/isomorphisms_c_c.ml

## Purpose
This module is intended to compare concrete C AST fragments modulo selected isomorphisms, such as commutativity in logical expressions. In the current snapshot it is effectively a stub.

## Important APIs/Data Structures
- `iso_e_e : Ast_c.expression -> Ast_c.expression -> bool`
- `iso_st_st : Ast_c.statement -> Ast_c.statement -> bool`
- `iso_t_t : Ast_c.fullType -> Ast_c.fullType -> bool`
- The commented sketch shows the planned recursive structural comparison strategy.

## Control Flow
All three exported functions immediately raise `Todo`. The commented block under `iso_e_e` indicates the intended recursive pattern matching over `Ast_c` nodes, especially special handling for `a && b` versus `b && a`.

## Dependencies
It opens `Common` and `Ast_c`, and it would rely heavily on the concrete C AST if implemented. Right now the only real dependency is the `Todo` exception from the shared utility layer.

## Integration Points
The interface suggests this module would be used when identical metavariables should compare modulo concrete-code isomorphisms. No active integration is visible in this subset because the functions are not implemented.

## Risks
The main risk is accidental use: any live call path will fail immediately. The presence of the interface can also mislead maintainers into assuming a feature exists when it does not.

## Test/Build Signals
Compilation only checks types because the functions are defined, but runtime tests would expose the `Todo` exception instantly. The commented assertion at the bottom shows the kind of equality test the authors expected to support.
