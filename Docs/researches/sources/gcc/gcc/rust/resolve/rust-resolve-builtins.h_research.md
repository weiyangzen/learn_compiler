# Research: sources/gcc/gcc/rust/resolve/rust-resolve-builtins.h

## Purpose
This header declares the builtin-seeding helpers used by the new resolver and type-checking pipeline.

## Important APIs/Data Structures
- Forward declaration of `NameResolutionContext`.
- `Builtins::setup_lang_prelude(NameResolutionContext&)`.
- `Builtins::setup_type_ctx()`.

## Control Flow
The intended lifecycle is two-step: first seed resolver-visible builtin names into the language prelude, then populate the type-checker builtin context once node IDs are known.

## Dependencies
This file is intentionally lightweight and only forward-declares the resolver context, keeping builtin initialization decoupled from large resolver headers.

## Integration Points
`NameResolutionContext` users and the late resolver are the direct callers. The two declared functions bridge resolver state and `TyTy` builtin state.

## Risks
The ordering constraint between the two functions is not encoded in the type system, so misuse is possible if callers are rearranged.

## Test/Build Signals
This is a minimal declaration header with no inline checks. Confidence comes from the implementation and from compiler startup flows that exercise builtin type resolution.
