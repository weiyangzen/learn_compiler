# Research: sources/gcc/gcc/rust/typecheck/rust-tyty.h

## Purpose
This header defines the core Rust type representation used by GCC Rust type checking. It models concrete, generic, inferred, callable, aggregate, reference, trait-object, placeholder, projection, opaque, and const-related types under the `Rust::TyTy` namespace, along with shared base interfaces and bounds/substitution support.

## Important APIs/Data Structures
- `enum TypeKind`: discriminant for every type node currently modeled, including `INFER`, `ADT`, `PARAM`, `CONST`, `FNDEF`, `FNPTR`, `PLACEHOLDER`, `PROJECTION`, `DYNAMIC`, `CLOSURE`, `OPAQUE`, and `ERROR`.
- `TypeBoundPredicate` and `TypeBoundsMappings`: represent trait bounds and super-trait relationships, support lookup, stringification, object-safety checks, associated-item lookup, and compatibility checks.
- `BaseType`: the root polymorphic type node. Important services:
  - identity/reference tracking via `ref`, `ty_ref`, `orig_ref`, and `combined` refs,
  - structural hooks such as `clone()`, `is_equal()`, `destructure()`, `monomorphized_clone()`, `contains_infer()`, `is_concrete()`,
  - bound reasoning via `satisfies_bound()` and `bounds_compatible()`,
  - non-RTTI casting helpers `is<T>()`, `as<T>()`, `try_as<T>()`.
- `CallableTypeInterface`: common interface for function definitions, function pointers, and closures.
- Generic/inference nodes:
  - `InferType` with `InferTypeKind` (`GENERAL`, `INTEGRAL`, `FLOAT`) and primitive-hint support.
  - `BaseGeneric` as a generic-resolvable subtype.
  - `ParamType` and `ConstParamType` for type and const parameters.
- Const modeling:
  - `BaseConstType` with `ConstKind` (`Decl`, `Value`, `Infer`, `Error`).
  - `ConstValueType`, `ConstInferType`, `ConstErrorType`.
- Aggregate and callable nodes:
  - `StructFieldType`, `VariantDef`, `ADTType`.
  - `FnParam`, `FnType`, `FnPtr`, `ClosureType`.
- Container and primitive nodes:
  - `ArrayType`, `SliceType`, `TupleType`, `ReferenceType`, `PointerType`.
  - `BoolType`, `IntType`, `UintType`, `FloatType`, `USizeType`, `ISizeType`, `CharType`, `StrType`, `NeverType`.
- Trait/associated type nodes:
  - `DynamicObjectType`, `PlaceholderType`, `ProjectionType`, `OpaqueType`.

## Control Flow
This file is mostly declarative, but it defines the interfaces that downstream passes use to move through the type system:
- Visitors traverse types through `accept_vis`.
- Consumers inspect `TypeKind` or use `is/as/try_as`.
- Generic resolution flows through `can_resolve()`, `resolve()`, and `handle_substitions(...)` on substitution-aware nodes.
- Bound-aware logic flows through `TypeBoundsMappings` and `BaseType::bounds_compatible`.
- Canonicalization flows through `BaseType::destructure()` and `monomorphized_clone()`, which are central to later unification.
- Callable types are normalized behind `CallableTypeInterface`, allowing code such as unification to compare signatures generically.

## Dependencies
- Internal GCC Rust headers:
  - `optional.h`
  - `rust-hir-map.h`
  - `rust-common.h`
  - `rust-identifier.h`
  - `rust-abi.h`
  - `rust-tyty-util.h`
  - `rust-tyty-subst.h`
  - `rust-tyty-region.h`
  - `rust-system.h`
  - `rust-hir.h`
- GCC `tree.h` for const-value storage.
- Forward declarations from `Rust::Resolver` for trait and associated item references.

## Integration Points
- This is the central contract between parser/HIR lowering, trait solving, substitution logic, type checking, and unification.
- `rust-unify.cc` depends directly on many of these accessors and node kinds.
- Trait/object support integrates through `TypeBoundPredicate`, `DynamicObjectType`, `PlaceholderType`, and `ProjectionType`.
- Generic substitution integrates through `SubstitutionRef`, `SubstitutionArgumentMappings`, and per-node `handle_substitions`.
- Closure and callable integration reaches into HIR via stored patterns, captures, and definition ids.
- Const generics integrate through `BaseConstType` and the const parameter/value/infer/error node family.

## Risks
- The header is large and broad in responsibility; changes ripple into most of the Rust frontend.
- Many APIs return raw owning or borrowed `BaseType*`, so lifetime and cloning discipline matter.
- Type identity is split across `ref`, `ty_ref`, and `orig_ref`; incorrect propagation can affect inference and alias resolution.
- Some comments explicitly mark incomplete or constrained semantics:
  - `NeverType` support is intentionally limited.
  - projection/associated-type resolution remains delicate.
  - object-safety and associated-item flows depend on trait metadata not visible in this file.
- The design mixes structural typing logic, trait bounds, region data, and substitution state into each node, which increases coupling.

## Test/Build Signals
- The file has include guards `RUST_TYTY`.
- Extensive inline comments document intended Rust semantics and known limitations, useful as expectations for regression tests.
- Compile success depends on the full GCC Rust frontend type infrastructure, not just standalone C++ syntax.
- The presence of specialized `is_equal`, `clone`, and substitution methods across many nodes indicates likely broad test coverage around type comparison, generic instantiation, and callable matching.
