# Research: sources/gcc/gcc/d/dmd/ctfe.h

## Purpose
This header declares expression node types that are specific to compile-time function evaluation and CTFE-backed runtime modeling, especially class references and interpreter-only placeholders.

## Important APIs/data structures
- `ClassReferenceExp`: wraps a `StructLiteralExp *value` representing a class instance snapshot and provides `originalClass()` plus `findFieldIndexByName`.
- `VoidInitExp`: marks an uninitialized value, optionally tied to a `VarDeclaration`.
- `ThrownExceptionExp`: carries the currently thrown `ClassReferenceExp`.
- `CTFEExp`: marker expression type used only by the interpreter.

## Control flow
These nodes are produced or consumed by CTFE/interpreter logic rather than general parsing. `ClassReferenceExp` is especially important because it stores class state in a form that later codegen can materialize as static data when needed.

## Dependencies
- Includes `tokens.h` and `expression.h`.
- Depends on expression, struct literal, class declaration, and variable declaration definitions from the broader AST.

## Integration points
- `decl.cc` uses `ClassReferenceExp` to build static class-instance data in `build_new_class_expr` and `layout_class_initializer`.
- Interpreter and semantic passes use the other CTFE-only expression nodes to model uninitialized values and exceptions.

## Risks
- CTFE nodes straddle semantic and codegen worlds; if their invariants drift, constant evaluation and static initializer emission can disagree.
- `ClassReferenceExp` relies on field-order correspondence with aggregate layouts, which is correctness-critical.

## Test/build signals
- Signals come from CTFE of class literals, default initialization, and compile-time exception paths.
- Regressions would surface as wrong static initializers, failed constant folding, or interpreter-only crashes.
