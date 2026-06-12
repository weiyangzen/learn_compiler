# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-visibility-resolver.cc

## Purpose
This implementation resolves each visible HIR item's declared visibility into a `ModuleVisibility` value stored in `Analysis::Mappings`.

## Important APIs/Data Structures
- `go(HIR::Crate&)` seeds crate visibility as public and traverses visible items.
- `resolve_module_path(...)` maps a `pub(in path)` restriction to a target module `DefId`.
- `resolve_visibility(...)` converts `HIR::Visibility` into `ModuleVisibility`.
- `resolve_and_update(...)` is a convenience helper for items that do not need to propagate their visibility to children.

## Control Flow
- The resolver tracks `current_module` as it enters and leaves nested modules.
- Private/public/restricted visibilities are mapped to either `create_public()` or `create_restricted(current_or_resolved_module)`.
- Enums and traits propagate their resolved visibility to variants or trait items respectively.
- Impl blocks recurse into contained impl items and reuse the same resolution logic.

## Dependencies
- Depends on HIR item/mapping APIs, name resolution context, and AST path resolution results already attached to HIR mappings.

## Integration Points
- This is the first substantive phase in `Privacy::Resolver::resolve`.
- `PubRestrictedVisitor` and `PrivacyReporter` depend on the mappings populated here.

## Risks
- `pub(crate)` is handled specially and currently returns success without a real crate `DefId`, which the comments call out as a FIXME.
- `ExternCrate`, `UseDeclaration`, `Union`, and `ExternBlock` visitors are empty or partial.
- The implementation assumes resolver lookup results are already consistent with HIR mappings.

## Test/Build Signals
- Incorrect resolution leads directly to later privacy false positives/negatives, so privacy regression tests are the key signal.
- Errors for non-module restriction paths are emitted immediately during resolution.
