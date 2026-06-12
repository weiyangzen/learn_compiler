# Research: sources/gcc/gcc/d/dmd/mtype.h

## Purpose
Defines the D type system AST and the bulk of type-query/manipulation APIs used by semantic analysis and backend lowering.

## Important APIs/data structures
The `Type` hierarchy covers primitives, arrays, pointers/references, functions/delegates, qualified names, aggregates, tuples, slices, null/noreturn, traits, mixins, and tags. Core enums include `TY`, `MODFlags`, `VarArgValues`, `Covariant`, `TRUST`, and `PURE`. `Parameter` and `ParameterList` model function parameters. Namespace helpers cover semantic entry points (`typeSemantic`, `trySemantic`), canonicalization (`merge`, `merge2`), type construction (`pointerTo`, `arrayOf`, qualifier builders), queries (`isScalar`, `needsDestruction`, `implicitConvTo`, `alignment`, `size`), and typeinfo-related helpers.

## Control flow
Parsing builds concrete `Type` nodes, semantic analysis resolves and merges them through `typeSemantic`, `toBasetype`, and qualifier/alias-this logic, and backend code consumes `ctype` plus helper predicates for lowering decisions. Function type flags encode later codegen behavior such as `nothrow`, `nogc`, `ref`, `scope`, and `return`.

## Dependencies
Depends on `arraytypes.h`, `ast_node.h`, `expression.h`, `globals.h`, and `visitor.h`, plus many forward-declared symbol/declaration classes. Under GCC builds it aliases backend `tree_node` as `type`.

## Integration points
This header is central to almost every other file in the subset: `hdrgen.h`, `target.h`, `typinf.h`, `statement.h`, `template.h`, `expr.cc`, and `imports.cc` all rely on it. `Type::ctype` is the explicit bridge into backend types.

## Risks
This is a very wide interface with many mutable fields and convenience constructors, so invariant drift is a major risk. Qualifier propagation, wildcard handling, alias-this recursion, and ABI-sensitive function-type flags can create subtle semantic/backend mismatches.

## Test/build signals
Signals include correct type canonicalization, overload matching, qualifier conversions, aggregate layout queries, and stable backend lowering for arrays, functions, delegates, classes, structs, and vectors.
