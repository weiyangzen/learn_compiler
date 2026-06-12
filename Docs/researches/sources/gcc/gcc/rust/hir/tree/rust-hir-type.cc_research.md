# Research: sources/gcc/gcc/rust/hir/tree/rust-hir-type.cc

## Purpose
This implementation file provides constructors, copy constructors, assignment operators, and selected semantic helpers for the concrete HIR type classes declared in `rust-hir-type.h`.

## Important APIs/Data Structures
It implements ownership logic for `ImplTraitType`, `TraitObjectType`, `ParenthesisedType`, `TupleType`, `NeverType`, `RawPointerType`, `ReferenceType`, `ArrayType`, `SliceType`, `InferredType`, `MaybeNamedParam`, and `BareFunctionType`.
`ParenthesisedType::to_trait_bound` is the main semantic helper in this file; it delegates to the enclosed type unless the conversion is already inside another parenthesized bound context.
Every composite type here deep-clones its owned `Type`, `Expr`, or `TypeParamBound` children.

## Control Flow
The file is dominated by construction and clone flow. Each copy constructor rebuilds vectors or child pointers using `clone_type`, `clone_expr`, or `clone_type_param_bound`. Assignment operators update base fields like `mappings` and `locus` and then rebuild owned children from the source object.
`ParenthesisedType::to_trait_bound` adds a small semantic branch: nested parentheses stop conversion, while a single outer parenthesized type forwards conversion to its inner type with `in_parens=true`.

## Dependencies
The file includes only `rust-hir-type.h`, which pulls in the broader type, bound, item, and common frontend infrastructure.

## Integration Points
These implementations back all polymorphic type cloning in this subset.
`TraitBound` integration is explicit through vectors of `TypeParamBound` and through `ParenthesisedType::to_trait_bound`.
Visitors in `rust-hir-visitor.cc` traverse the child structure established here, especially bounds, base types, size expressions, lifetime lists, function parameters, and return types.

## Risks
Several assignment operators reserve and append cloned vectors without clearing existing contents first. If these operators run on non-empty destinations, duplicate accumulation is possible.
`BareFunctionType::operator=` clones `return_type` unconditionally, while the copy constructor guards with `has_return_type`; if null return types are valid here, assignment is riskier than construction.
Ownership-heavy code across many classes raises the usual risk of subtle divergence between copy constructor and assignment semantics.

## Test/Build Signals
There are no direct tests in this file. Build and runtime confidence come from any pass that copies HIR types, especially those exercising reassignment rather than one-shot construction.
The explicit deep-copy code is a signal that semantic correctness depends on tree ownership isolation, not shared subtrees.
