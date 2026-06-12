# Research: sources/cargo/tests/testsuite/build_script_extra_link_arg.rs

## Purpose
This file tests Cargo's handling of build-script-emitted extra linker arguments. It verifies which directives are accepted, which target kinds receive them, when they must error because a target is missing, and how far those arguments are allowed to propagate through dependency edges.

## Important APIs/Data Structures
- `project()` and helper manifest constructors `basic_bin_manifest`, `basic_lib_manifest`, and `basic_manifest` generate focused crates for each target shape.
- `p.cargo(..).with_stderr_data(..).without_status()` is used heavily because bogus linker flags are expected to reach rustc/linkers even if final linker exit codes vary by platform.
- Build-script directives under test include:
  - `cargo::rustc-link-arg`
  - `cargo::rustc-link-arg-bins`
  - `cargo::rustc-link-arg-bin=BIN=ARG`
  - `cargo::rustc-link-arg-tests`
  - `cargo::rustc-link-arg-benches`
  - `cargo::rustc-link-arg-examples`
  - `cargo::rustc-link-arg-cdylib`
  - `cargo::rustc-cdylib-link-arg`
- `Package::new(...).publish()` provides registry dependencies for transitive propagation cases.

## Control Flow
The test flow is mostly directive-oriented:
1. Construct a crate with a particular target layout: single bin, multiple bins, lib+tests, benches, examples, or cdylib.
2. Emit one or more linker-argument directives from `build.rs`.
3. Run the relevant Cargo command (`build`, `test`, `bench`, or `test --doc`) in verbose mode.
4. Assert whether rustc/rustdoc command lines include the expected `-C link-arg=...`, or whether Cargo rejects the directive with a specific validation error.

Special branches:
- Missing-target tests mutate `build.rs` several times to confirm Cargo reports absent bin targets and malformed `bin=arg` syntax.
- Transitive tests distinguish allowed and forbidden propagation, including the historical regression where `cdylib` link args from a dependency affected its parent.
- The final unit-test regression check ensures cdylib-only link args do not leak into `cargo test --lib`.

## Dependencies
- Harness imports from `crate::prelude::*` and `cargo_test_support::{project, basic_*_manifest, str}`.
- Registry support comes from `cargo_test_support::registry::Package`.
- Behavior is partly platform-sensitive because unknown linker flags may be warnings on MSVC, which is why several tests avoid hard status assertions.

## Integration Points
- Validates Cargo's translation of build-script output into rustc and rustdoc linker flags for bins, doctests, tests, benches, examples, and cdylibs.
- Exercises Cargo's target discovery and target-name validation logic.
- Checks dependency-boundary behavior so link arguments affect only the owning package/target kinds intended by the directive.
- Covers backward-compatibility aliasing between `rustc-cdylib-link-arg` and `rustc-link-arg-cdylib`.

## Risks
- Because many tests intentionally pass bogus flags, linker behavior differences across platforms can blur whether a failure came from Cargo or the downstream linker.
- Command-line ordering and target scoping are subtle; regressions may appear only for one target family while others still pass.
- The `cdylib_link_arg_transitive` test currently encodes a warning for historical compatibility and notes it may become an error later.
- Multi-bin targeting relies on exact manifest/bin naming; changes to Cargo's naming or validation wording would break assertions.

## Test/Build Signals
- High-signal command matching proves the flags reach the intended rustc/rustdoc invocation.
- Error-path tests verify Cargo rejects impossible directives before compilation when the package lacks the referenced target.
- Regression signal is strong around transitive propagation: one test confirms no leak for generic link args, another documents current cdylib warning behavior, and another ensures unit tests stay isolated from cdylib-only link args.
- Target-family breadth is good: bins, named bins, doctests, tests, benches, examples, cdylibs, and unit tests are all covered.
