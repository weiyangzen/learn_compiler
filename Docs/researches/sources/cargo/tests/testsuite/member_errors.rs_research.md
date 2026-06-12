# Research: sources/cargo/tests/testsuite/member_errors.rs

## Purpose
This file verifies that workspace/member-related failures carry the right structured error context. It focuses on deserialization failures in member manifests, I/O errors from broken member dependency paths, and resolver errors that should identify the failing package.

## Important APIs and Data Structures
The tests use `cargo::core::Workspace`, `cargo::core::compiler::UserIntent`, `cargo::core::resolver::ResolveError`, `cargo::ops::CompileOptions`, and `cargo::util::errors::ManifestError`. They also construct `GlobalContext` and inspect `manifest_causes()` and `package_path()` to validate structured error data rather than only human-readable text.

## Control Flow
The first test runs `cargo check` and matches a manifest parse failure pointing at `bar/Cargo.toml`. The second constructs a `Workspace` directly, expects it to fail, downcasts the top-level error to `ManifestError`, and then asserts the chain of manifest paths from root manifest to missing nested manifest. The third initializes a registry, compiles a workspace with an impossible version requirement, downcasts the failure to `ResolveError`, and checks that the `package_path` contains the member package ID for `bar`.

## Dependencies
This file depends on Cargo internals, the testsuite prelude, project/registry/path helpers, `str!` snapshots, and `cargo_util_terminal::Shell`. It is more internal than most tests because it inspects typed error values directly.

## Integration Points
The suite spans manifest loading, workspace construction, dependency-path validation, dependency resolution, and error downcasting. It confirms that Cargo's internal error objects preserve enough structure for higher layers or future diagnostics to explain which workspace member actually failed.

## Risks
Changes in error layering or downcast types can silently discard context even if top-level messages still look reasonable. This file is therefore a guard against accidental flattening of causal chains in workspace-related errors.

## Test/Build Signals
Signals include exact stderr for the deserialization case and successful typed assertions on `ManifestError` and `ResolveError` internals for the other two cases. A failure here often means Cargo still errors, but with degraded structure or attribution.
