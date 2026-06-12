# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-reporter.h

## Purpose
This header declares the HIR visitor that reports privacy violations after visibility resolution has completed.

## Important APIs/Data Structures
- `PrivacyReporter` inherits both `HIRExpressionVisitor` and `HIRStmtVisitor`.
- Constructor inputs are `Analysis::Mappings`, immutable name resolution, and type-check context references.
- Key private helpers are `check_for_privacy_violation`, `check_base_type_privacy`, and `check_type_privacy`.
- `current_module` records traversal context.

## Control Flow
- Public `go(HIR::Crate&)` is the pass entry.
- The visitor surface spans expressions, items, and statements so privacy checks can happen at use sites and explicit type positions.

## Dependencies
- Includes HIR expression/map/visitor/type-check headers and name-resolution context.

## Integration Points
- Intended to run after visibility has been resolved and before later phases rely on privacy-clean HIR.

## Risks
- The large override surface means coverage can drift as new HIR node types are added.
- Item-visitation support is incomplete compared with full HIR coverage.

## Test/Build Signals
- Build-time mismatches in visitor interfaces will be caught quickly.
- Runtime validation depends on privacy regression tests.
