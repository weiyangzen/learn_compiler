# Research: sources/cargo/tests/testsuite/cargo_info/mod.rs

## Purpose

This Rust file contributes to the Cargo testsuite surface at `sources/cargo/tests/testsuite/cargo_info/mod.rs`.

Its main role is aggregation: it wires sibling scenario modules into the enclosing testsuite so the harness compiles and executes them together.

## Important APIs and Data Structures

- Local functions: `init_registry_without_token`.
- Sibling test modules declared through `mod`: `basic`, `crate_name_normalization_from_hyphen_to_underscore`, `crate_name_normalization_from_underscore_to_hyphen`, `features`, `features_activated_over_limit`, `features_activated_over_limit_verbose`, `features_deactivated_over_limit`, `git_dependency`, `help`, `not_found`, `path_dependency`, `pick_msrv_compatible_package`, ...

## Control Flow

Control flow is shallow and file-local; the code mostly sets up static data or helper definitions that neighboring tests consume.

## Dependencies

Registry-backed scenarios depend on the synthetic registry machinery in `cargo_test_support::registry` to publish packages and resolve metadata deterministically.

## Integration Points

Its main integration point is the Rust module tree: each declared submodule must exist as a sibling path and will be compiled as part of this testsuite branch.

The module integrates with the parent `cargo_info` support layer through `init_registry_without_token`, which shapes registry authentication behavior for these tests.

## Risks

Because the file is small, its main risk is indirection: behavior may appear trivial locally while relying on conventions defined elsewhere in the harness.

## Test and Build Signals

Compilation of this file inside the testsuite is the primary signal; there are no richer local assertions here.
