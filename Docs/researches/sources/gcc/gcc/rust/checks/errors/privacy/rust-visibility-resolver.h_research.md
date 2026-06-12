# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-visibility-resolver.h

## Purpose
This header declares the visible-item visitor that resolves HIR visibility syntax into `ModuleVisibility` objects.

## Important APIs/Data Structures
- Public API: constructor, `go(HIR::Crate&)`, `resolve_module_path(...)`, `resolve_visibility(...)`, `resolve_and_update(...)`, and `peek_module()`.
- Private state includes shared `Analysis::Mappings`, immutable name resolution, and `current_module`.

## Control Flow
- The intended workflow is traversal-based: enter a module, resolve each visible item's visibility, and write results into mappings.

## Dependencies
- Includes HIR items/visitors/maps and `rust-name-resolution-context.h`.

## Integration Points
- Forms the first stage of the privacy pass pipeline.

## Risks
- The public surface is broader than currently used; `peek_module()` is declared but not implemented in the visible subset.
- Any mismatch between HIR path mappings and resolver state will surface here first.

## Test/Build Signals
- Build-time interface use by other privacy code is the static signal.
- Runtime privacy-resolution tests validate the semantics.
