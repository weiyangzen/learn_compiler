# Research: sources/cargo/tests/testsuite/direct_minimal_versions.rs

## Purpose
This file verifies the unstable `-Zdirect-minimal-versions` resolver mode. The intent is to prove that Cargo minimizes only direct dependencies while leaving transitive dependencies at the newest compatible versions unless forced otherwise.

## Important APIs/Data Structures
- `Package::new(...).publish()`: seeds the dummy registry with specific version graphs, including yanked releases and conflicting ranges.
- `project()` and inline manifests: define direct dependencies, dev-dependencies, and explicit indirect requirements.
- `p.cargo("generate-lockfile -Zdirect-minimal-versions")`: exercises the resolver without compiling code.
- `masquerade_as_nightly_cargo(&["direct-minimal-versions"])`: enables the unstable mode.
- `p.read_lockfile()`: inspects the selected versions in `Cargo.lock`.
- `with_status(101)` and exact stderr fixtures: assert conflict explanations when minimal direct choices make the graph unsatisfiable.

## Control Flow
The tests build small registry graphs, run lockfile generation under direct-minimal mode, and then inspect either the lockfile contents or the resolver failure message. Scenarios cover a simple direct dependency, direct/dev dependency conflicts, yanked minimum versions, indirect dependencies that should stay at the maximal compatible version, and a conflict where an explicitly requested indirect version collides with the version implied by the minimized direct dependency.

## Dependencies
- `crate::prelude::*`.
- `cargo_test_support::registry::Package`.
- `cargo_test_support::{project, str}` for setup and fixture matching.

## Integration Points
This suite exercises Cargo's dependency resolver, yanked-version filtering, lockfile generation, and unstable feature gating. It is a targeted check on the semantics difference between "minimal everything" and "minimal direct only."

## Risks
Resolver behavior is easy to change accidentally when refactoring version selection heuristics. The major risk is semantic drift where Cargo starts minimizing transitive dependencies too aggressively, or fails to minimize direct dependencies consistently across normal, dev, and conflicting graphs. Because the assertions rely on exact lockfile membership and error text, resolver UX changes can also ripple into the suite.

## Test/Build Signals
Positive signals are `[ADDING]` messages selecting the lowest compatible direct version and lockfiles containing only the expected direct minimums. Negative signals are status `101` with clear "failed to select a version" conflicts showing the previously selected minimized package that caused the incompatibility.
