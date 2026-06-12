# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-common.h

## Purpose
This header defines `ModuleVisibility`, the shared visibility abstraction used by all privacy passes to describe whether an item is public or restricted to a specific module.

## Important APIs/Data Structures
- `ModuleVisibility::Type` has `Unknown`, `Public`, and `Restricted`.
- Factory helpers `create_public()` and `create_restricted(DefId)` build valid values.
- Accessors expose the kind and associated restricting module `DefId`.

## Control Flow
- There is no algorithm here; it is a small value type used as shared pass state.

## Dependencies
- Depends on `rust-mapping-common.h` for `DefId` and `UNKNOWN_DEFID`.

## Integration Points
- Stored in `Analysis::Mappings` by `VisibilityResolver`.
- Read by `PubRestrictedVisitor` and `PrivacyReporter`.

## Risks
- `Unknown` is a sentinel state that later code often treats as unreachable.
- The design models restriction only by module `DefId`, so more nuanced visibility semantics would require extension.

## Test/Build Signals
- No direct tests are present.
- Correct propagation is validated indirectly by privacy pass behavior.
