# Research: sources/gcc/gcc/d/dmd/aggregate.h

## Purpose
This header defines the DMD AST classes for aggregates: structs, unions, classes, interfaces, and shared support types such as base-class records and aggregate state flags. It is the backbone for layout, inheritance, constructors/destructors, vtables, and runtime type information.

## Important APIs/data structures
- `AggregateDeclaration`: common base with `type`, `fields`, `structsize`, `alignsize`, nesting links, `aliasthis`, constructors/destructors, visibility, and backend `sinit`.
- `StructDeclaration`, `UnionDeclaration`, `ClassDeclaration`, `InterfaceDeclaration`: concrete aggregate nodes.
- `BaseClass`: stores base type, resolved class symbol, object offset, and interface vtable slice.
- Enums `Sizeok`, `Baseok`, `ClassKind`: progress/state tracking for layout and language linkage.
- Helper APIs in namespace `dmd`: `fill`, `fillVtbl`, `vtblSymbol`, `search_toString`, `semanticTypeInfoMembers`, `isFuncHidden`.

## Control flow
This file is declarative, but it defines the data flow used by semantic and codegen phases. Aggregates progress through base-resolution and size-computation states, accumulate members and fields, then expose enough metadata for downstream passes to generate initializers, TypeInfo, vtables, hidden `this` links for nested aggregates, and special member functions.

## Dependencies
- Inherits from `ScopeDsymbol` in `dsymbol.h`.
- Uses Objective-C integration state from `objc.h`.
- References declarations and expressions from multiple DMD subsystems.

## Integration points
- `decl.cc` consumes aggregate metadata to emit static initializers, class info, vtables, and field declarations.
- Semantic passes use `Sizeok`/`Baseok`, `fillVtbl`, and `fill` to finalize layout and initialization.
- Traits, documentation, and CTFE logic all depend on this shared aggregate representation.

## Risks
- The classes combine semantic state, ABI state, and backend hooks, so partial initialization can leak into later phases.
- Nested aggregates and multiple destructor-related fields (`aggrDtor`, `dtor`, `tidtor`, `fieldDtor`) are easy to misuse without a clear ABI distinction.
- Base-class offsets and interface vtables are correctness-critical for codegen and runtime dispatch.

## Test/build signals
- Aggregate-heavy builds are the main signal: inheritance, nested types, destructors, TypeInfo, class literals, and vtable emission.
- Regressions usually appear as layout mismatches, hidden-member resolution problems, or bad class/interface dispatch.
