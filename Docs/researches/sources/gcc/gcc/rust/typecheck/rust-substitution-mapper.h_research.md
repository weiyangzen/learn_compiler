# Research: sources/gcc/gcc/rust/typecheck/rust-substitution-mapper.h

## Purpose
`rust-substitution-mapper.h` declares the visitor-based substitution helpers used to instantiate generic TyTy nodes, propagate existing substitutions, and read substitutions back out of instantiated types.

## Important APIs/Data Structures
- `SubstMapper` exposes `Resolve` and `InferSubst` for HIR-argument-driven instantiation.
- `SubstMapperInternal` exposes `Resolve` for precomputed `TyTy::SubstitutionArgumentMappings` and `mappings_are_bound` as a utility check.
- `SubstMapperFromExisting` exposes `Resolve` for replaying substitutions from one concrete type onto another receiver.
- `GetUsedSubstArgs` exposes `From` to extract used substitution arguments from a TyTy node.
- All classes are `TyTy` visitors and therefore rely on each TyTy kind’s `handle_substitions`, `infer_substitions`, or `get_substitution_arguments` support.

## Control Flow
The header outlines four distinct substitution workflows:
1. explicit or inferred substitution from source-level generics;
2. direct substitution from an already built mapping set;
3. substitution transfer from one concrete type instance to another;
4. substitution introspection from an instantiated type.
This split keeps callers from overloading one generic API with several semantically different tasks.

## Dependencies
- `rust-tyty.h` and `rust-tyty-visitor.h`.
- HIR generic arguments and regions through the TyTy/HIR interfaces referenced by method signatures.

## Integration Points
These declarations are used by expression path resolution, type path resolution, impl probing, associated type resolution, and item self-type inference. Together they form the generic-instantiation layer of the type checker.

## Risks
- Many visitor overrides are marked `rust_unreachable()`, so callers must route only supported TyTy kinds into each mapper.
- The API surface distinguishes between source-level generic arguments and internal substitution mappings; using the wrong mapper would produce either wrong types or silent no-ops.
- `mappings_are_bound` exposes a low-level concept that is easy to misuse if callers do not understand TyTy binding semantics.

## Test/Build Signals
The existence of three mapper classes plus an argument extractor indicates substitution behavior is complex enough to warrant specialized paths. That is a good signal that generic, associated-item, and closure tests likely exercise these APIs heavily through higher layers.
