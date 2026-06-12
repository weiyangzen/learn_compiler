# Research: sources/cmake/Source/cmGenExContext.h

## Purpose
Declares the `cm::GenEx::Context` value object used to describe the environment for generator-expression evaluation.

## Important APIs/Data Structures
- Fields: `cmLocalGenerator const* LG`, `std::string Config`, and `std::string Language`.
- Methods: constructor plus `SetCMP0189` and `GetCMP0189`.
- Private optional `CMP0189` stores a context-local policy override.

## Control Flow
- The type is intentionally simple and immutable in most fields so evaluators can pass it by value into nested evaluation structures.
- Only CMP0189 is mutable after construction, reflecting a targeted need to override that policy during some evaluation paths.

## Dependencies
- References `cmLocalGenerator`, `cmPolicies`, and `cm::optional`.

## Integration Points
- Shared across generator-expression parsing/evaluation code.
- Provides a narrow contract between callers that know the outer configure/generate environment and evaluators that need only a compact snapshot.

## Risks
- The type currently encodes only one policy override; if more ad hoc fields are added, it may drift from a clean context object into a miscellaneous state bucket.

## Test/Build Signals
- Build verification is mostly interface consistency.
- Behavior tests should target policy override and context propagation through evaluator calls.
