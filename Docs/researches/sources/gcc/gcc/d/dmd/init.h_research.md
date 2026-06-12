# Research: sources/gcc/gcc/d/dmd/init.h

## Purpose
Defines the front-end initializer AST hierarchy for D and ImportC, covering default, void, error, struct, array, expression, and designated C initializers, plus conversion hooks into semantic expressions.

## Important APIs/data structures
Base class `Initializer` stores `loc`, `kind`, and `semanticDone`, with typed downcast helpers. Derived nodes include `VoidInitializer`, `DefaultInitializer`, `ErrorInitializer`, `StructInitializer`, `ArrayInitializer`, `ExpInitializer`, and `CInitializer`. `Designator` and `DesigInit` support C designated initialization. Namespace APIs `initializerToExpression` and `initializerSemantic` are the semantic bridge.

## Control flow
Parsing produces a specific initializer node. Semantic passes call `initializerSemantic`, possibly mutating the initializer and inferring/adjusting target type `tx`. When lowering or constant folding needs expression form, `initializerToExpression` converts the initializer tree into an `Expression`.

## Dependencies
Uses `ast_node.h`, `globals.h`, `arraytypes.h`, and `visitor.h`, plus forward-declared `Identifier`, `Expression`, and `Type`.

## Integration points
Consumed by variable and aggregate declarations, constant evaluation, and backend lowering in `expr.cc`, which calls `dmd::initializerToExpression` for constant variable access. C initialization support also couples this header to ImportC parsing/semantics.

## Risks
Initializers encode partially typed syntax, so semantic ordering is important. The parallel arrays in `StructInitializer` and `ArrayInitializer` can drift if not updated consistently. ImportC designated initializers add extra shape complexity that general D initialization code may not expect.

## Test/build signals
Signals include successful semantic conversion of aggregate and scalar initializers, correct constant folding for immutable/const variables, and proper backend handling of struct and array initialization patterns.
