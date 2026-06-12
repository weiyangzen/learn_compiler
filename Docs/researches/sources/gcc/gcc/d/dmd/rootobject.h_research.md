# Research: sources/gcc/gcc/d/dmd/rootobject.h

## Purpose
Defines the minimal root object abstraction and custom dynamic-cast tagging used across the front-end object hierarchy.

## Important APIs/data structures
`DYNCAST` enumerates object categories such as expression, dsymbol, type, identifier, tuple, parameter, statement, condition, template parameter, and initializer. `RootObject` provides virtual `toChars`, `toString`, and `dyncast`. `hash_t` aliases `size_t`.

## Control flow
Derived AST/support classes override `dyncast` and printable methods. Callers use the enum as a lightweight substitute for RTTI-heavy `dynamic_cast`, especially in performance-sensitive semantic code.

## Dependencies
Depends on `root/dsystem.h` and `root/dcompat.h`, and forward-declares `OutBuffer`.

## Integration points
`Identifier`, `Tuple`, `Catch`, and many AST node classes in other headers ultimately derive from `RootObject` or rely on the same `DYNCAST` protocol.

## Risks
The manual cast taxonomy must stay synchronized with the actual class hierarchy. If a derived class forgets to override `dyncast`, type-dispatch bugs will be silent and hard to localize.

## Test/build signals
Signals include successful visitor/downcast behavior and readable object formatting in diagnostics and debugging.
