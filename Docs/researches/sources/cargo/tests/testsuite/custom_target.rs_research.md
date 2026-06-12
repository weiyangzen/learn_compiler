# Research: sources/cargo/tests/testsuite/custom_target.rs

## Purpose
This file covers Cargo support for custom JSON target specifications. It checks stable/nightly gating, minimal no-core builds against custom targets, dependency handling, rebuild invalidation when the spec changes, crate-type relearning, and the cache key choice that ignores the JSON file path.

## Important APIs/Data Structures
- `MINIMAL_LIB`: shared no-core/lang-items source used to make custom targets compile with minimal runtime assumptions.
- `target_spec_json()`: emits a baseline target-spec JSON document for the synthetic target.
- `project()`, `.file(...)`, `.build()`: constructs projects with inline custom target files.
- `masquerade_as_nightly_cargo(...)`: enables unstable feature gates such as `json_target_spec`.
- `fs::read_to_string` and `fs::write`: mutate the target spec during the test to trigger rebuilds or change supported crate types.
- `with_status(...)` and `with_stderr_data(...)`: assert gating failures and rebuild behavior.

## Control Flow
The file begins with gating tests that prove `.json` targets are rejected on stable, whether the target arrives from CLI, environment config, or artifact dependency metadata. Nightly-only tests then build no-core libraries and bins against a generated JSON target, run doctests to verify the `rustdoc --target` argument shape, mutate the spec to prove rebuilds occur when semantic content changes, and mutate it again to enable dynamic linking so Cargo relearns crate-type support. The final test demonstrates that changing only the file path to an equivalent target spec does not invalidate the build.

## Dependencies
- `crate::prelude::*` for harness functions.
- `cargo_test_support::{basic_manifest, project, str, target_spec_json}` for project setup and canonical custom-target content.
- `std::fs` for direct spec-file rewrites.

## Integration Points
This suite exercises manifest parsing, config/env parsing, build graph invalidation, rustdoc target forwarding, and Cargo's target-info caching. The artifact-dependency case also ties custom-target parsing into newer dependency specification features rather than only top-level command handling.

## Risks
Custom target support is heavily feature-gated and closely coupled to rustc internals like lang items and crate-type availability, so upstream compiler changes can easily disturb these tests. The caching behavior is subtle: Cargo must rebuild when target semantics change, but remain fresh when only the filesystem path changes. A mistake in that boundary causes either stale builds or unnecessary rebuilds.

## Test/Build Signals
Key positive signals are successful nightly builds and doctests with `-Zjson-target-spec`, explicit `[FRESH]` vs `[COMPILING]` transitions across repeated invocations, and successful recompilation after spec mutation. Negative signals include the stable-channel error requiring `-Zjson-target-spec` and the initial `cdylib` build failure before `"dynamic-linking": true` is added.
