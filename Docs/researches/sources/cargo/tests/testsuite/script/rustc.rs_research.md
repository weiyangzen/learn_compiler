# Research: sources/cargo/tests/testsuite/script/rustc.rs

## Purpose
This file validates Cargo’s handling of rustc frontmatter fixtures for embedded manifests. It also self-checks that every fixture in `rustc_fixtures/` has a generated test entry.

## Important APIs/Data Structures
- `ensure_all_fixtures_have_tests()`: reads the source of this file, regenerates the code-generated block, and compares it with `assert_data_eq!`.
- `Fixture`: groups one `.rs` input with optional `.stdout` or `.stderr` expectation files.
- `file_to_fn` and `sanitize_path`: normalize fixture names into Rust function names and repo-relative paths.
- `assert_success` / `assert_failure`: run `cargo -Zscript read-manifest --manifest-path script` against synthesized projects.

## Control Flow
The file first reconstructs expected generated tests by scanning `rustc_fixtures/`, grouping same-stem files, filtering valid entries, and formatting the generated Rust test functions. The remainder is a generated list of one test per fixture, each dispatching to `assert_success` or `assert_failure` depending on whether a `.stderr` file exists.

## Dependencies
- `snapbox` for source comparison and data loading.
- `cargo_test_support::project()` for creating a temporary single-file package.
- `crate::prelude::*` for the nightly cargo test harness.

## Integration Points
- Bridges fixture files under `script/rustc_fixtures/` into executable Cargo tests.
- Uses Cargo’s `read-manifest` subcommand to validate frontmatter parsing without incurring full dependency resolution or compilation.
- Acts as the maintenance guardrail for adding/removing fixture files.

## Risks
- The code-generation contract is brittle by design: fixture naming, duplicate stems, or unsupported expectation extensions panic immediately.
- The harness only exercises manifest reading, so compile-time interactions beyond frontmatter extraction remain outside this file’s scope.

## Test/Build Signals
- `ensure_all_fixtures_have_tests` fails if the checked-in generated section is stale.
- Success fixtures compare JSON manifest output; failure fixtures compare normalized stderr and require exit status `101`.
