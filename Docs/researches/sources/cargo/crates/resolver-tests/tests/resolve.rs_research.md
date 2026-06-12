# Research: sources/cargo/crates/resolver-tests/tests/resolve.rs

## Purpose
Provides the main deterministic integration suite for Cargo's resolver, covering basic resolution, backtracking behavior, duplicate versions, sys crate/link constraints, skipped irrelevant alternatives, error messages, and pathological performance cases.

## Important APIs/data structures
- Large collection of `#[test]` functions using helper constructors from `resolver_tests::helpers`.
- Uses `resolve`, `resolve_with_global_context`, and assertion helpers `assert_contains`/`assert_same`.
- Uses `snapbox` for exact error-message snapshots in the final tests.

## Control flow
- Early tests validate core behaviors: empty roots, direct/transitive deps, dev deps, source identity, version choice, incompatibilities, and case/hyphen mismatches.
- Middle tests focus on backtracking and performance-sensitive search:
  - deep backtracking
  - allowing multiple compatible versions
  - `links`/`-sys` constraints
  - constrained sibling/cousin scenarios
  - large equivalent-backtracking spaces
  - incomplete-information skipping after yanking unused packages
  - large conflict-cache and missing-feature slow cases
- Final tests assert error quality, including missing-package messages, cycle diagnostics, and shortest-path conflict explanations.

## Dependencies
- Internal helper DSL and resolver entrypoints.
- Cargo core types and `GlobalContext`.
- External: `snapbox`.

## Integration points
- This is the most comprehensive fixed-fixture suite built on top of the harness in `src/lib.rs`.
- Several tests reference historical Cargo issues and encode their minimized reproductions.

## Risks
- Some tests are intentionally large (`DEPTH`, `BRANCHING_FACTOR`, many versions) and act as performance guards; they can become slow or flaky if resolver heuristics regress.
- Error-message snapshot tests are sensitive to wording and path-selection changes.
- A few tests intentionally call `resolve` without asserting success just to make sure panics or pathological loops do not occur.

## Test/build signals
- Primary deterministic regression signal for resolver correctness and diagnostic quality.
