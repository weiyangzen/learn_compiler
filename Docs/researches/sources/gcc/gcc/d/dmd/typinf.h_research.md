# Research: sources/gcc/gcc/d/dmd/typinf.h

## Purpose
Declares the semantic helpers that decide whether runtime type information is needed and how associative-array-specific typeinfo should be materialized.

## Important APIs/data structures
APIs include `genTypeInfo`, `isSpeculativeType`, `builtinTypeInfo`, `makeNakedAssociativeArray`, `getTypeInfoAssocArrayDeclaration`, and free function `getTypeInfoType`.

## Control flow
Semantic analysis asks these helpers whether a type needs typeinfo, whether a built-in path exists, and which type/typeinfo declaration should be attached for runtime use. Associative arrays have dedicated handling because their key/value shape affects generated metadata.

## Dependencies
Depends on `globals.h` and forward-declares expression, type, scope, and typeinfo declaration classes.

## Integration points
Works directly with `mtype.h` and declaration/typeinfo classes in the broader front-end. `expr.cc` also consumes `Type::vtinfo` when lowering `typeid`.

## Risks
Typeinfo generation sits on the boundary between semantic requirements and runtime ABI. Wrong speculative/builtin decisions can either over-generate symbols or miss required runtime metadata.

## Test/build signals
Signals include correct `typeid` lowering, expected typeinfo emission for associative arrays, and absence of missing runtime metadata at link or execution time.
