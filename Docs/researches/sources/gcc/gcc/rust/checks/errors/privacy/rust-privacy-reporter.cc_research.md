# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-reporter.cc

## Purpose
This file implements the privacy diagnostics walker. It traverses HIR items, expressions, and statements, checking whether referenced items and explicit types are visible from the current module context.

## Important APIs/Data Structures
- `PrivacyReporter::go(HIR::Crate&)` drives crate traversal and proc-macro-specific export checks.
- `check_for_privacy_violation(...)` resolves a use-site node to its referenced item and validates the stored `ModuleVisibility`.
- `check_type_privacy(...)` and `check_base_type_privacy(...)` recursively inspect resolved `TyTy` types.
- `current_module` tracks module nesting as an optional `NodeId`.

## Control Flow
- Before normal traversal, proc-macro crates are checked so only allowed public macro entry points are exported.
- Expression/statement visitors largely recurse into children, inserting privacy checks on path-like forms and explicit type positions.
- Type privacy recursively descends through references, pointers, arrays, slices, tuples, fn pointers, placeholders, and projections until it reaches referenceable items.
- Module visitation updates `current_module`, walks children, then restores the previous module.

## Dependencies
- Depends on HIR visitors, mappings, immutable name resolution, type-check context, session options, and attribute constants.

## Integration Points
- Runs after `VisibilityResolver` populated mapping visibility information.
- Uses the same name-resolution context that resolved HIR paths during earlier compilation.

## Risks
- The file contains many explicit TODO/FIXME gaps: closures, field visibility, struct expression type checks, item-type privacy in aliases/structs/enums/unions, extern blocks, and several expression kinds.
- `check_for_privacy_violation` silently returns if name resolution or visibility lookup fails, which may hide incomplete compiler state.
- The proc-macro export rule is enforced here rather than in a dedicated pass.

## Test/Build Signals
- Diagnostics such as `E0603` are the primary observable signal.
- Proc-macro crate tests and type privacy regressions should exercise both direct-use and explicit-type checks.
