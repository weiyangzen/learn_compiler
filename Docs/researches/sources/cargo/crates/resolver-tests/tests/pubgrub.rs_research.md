# Research: sources/cargo/crates/resolver-tests/tests/pubgrub.rs

## Purpose
Holds targeted regression tests for PubGrub-era resolver behavior, especially around features, optional dependencies, renamed crates, weak dependencies, duplicate links crates, and SAT-vs-resolver mismatches.

## Important APIs/data structures
- 28 numbered `#[test]` cases using helper DSLs like `pkg`, `pkg_dep_with`, `dep_req_kind`, and `ToDep`.
- Common validation path: `resolve_and_validated`, `resolve_and_validated_raw`, or direct comparison of `resolve` vs `SatResolver::sat_resolve`.

## Control flow
- Each test builds a small synthetic registry and a root dependency set, then asserts one of:
  - Cargo resolves and the SAT model agrees,
  - Cargo rejects and the SAT model also rejects,
  - Cargo rejects while the SAT model accepts for known unsupported cases such as weak dependencies or cycles.
- The sequence of tests escalates through:
  - renamed package handling,
  - prerelease semver filtering,
  - cyclic features and optional dependencies,
  - build/dev dependency name collisions,
  - weak dependency semantics,
  - feature shadowing,
  - implicit/default feature activation,
  - dependency-feature propagation.

## Dependencies
- Internal helpers and `SatResolver`.
- Cargo core dependency types.

## Integration points
- Complements broad proptests with hand-curated minimal regressions for subtle feature-resolution semantics.
- Documents intentional gaps in the SAT model and current resolver limitations through paired assertions.

## Risks
- The file mixes "should resolve" and "SAT known limitation" cases, so future maintainers need to read assertions carefully before changing expectations.
- Numbered tests encode historical issue ordering more than conceptual grouping.

## Test/build signals
- Strong edge-case regression coverage, especially for feature unification and optional-dependency semantics that are difficult to hit via random generation.
