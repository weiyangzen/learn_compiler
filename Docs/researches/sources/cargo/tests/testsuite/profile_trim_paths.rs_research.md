# Research: sources/cargo/tests/testsuite/profile_trim_paths.rs

## Purpose

This file tests Cargo’s unstable `trim-paths` profile option and the corresponding `-Ztrim-paths` behavior. It verifies gating, option parsing, inheritance, remap flag generation, behavior across dependency sources, build-script environment propagation, debug info trimming, and rustdoc interactions.

## Important APIs and Data Structures

- `project()`, `Package::new(...)`, `git::new(...)`, and path-based fixtures: These create local, registry, git, and external path dependencies so the tests can observe source-specific remapping behavior.
- `masquerade_as_nightly_cargo(&["-Ztrim-paths"])`: Enables unstable feature paths in the harness.
- `with_stderr_data`, `with_stdout_data`, `with_stderr_line_without`, `with_stderr_does_not_contain`: The suite relies on matching emitted remap flags and runtime `file!()` output.
- OS-specific `object_works` modules:
  - macOS uses `nm`.
  - Linux uses `readelf`.
  - MSVC uses `strings`.
- `object_works_helper(split_debuginfo, run)`: Core helper that compares untrimmed and trimmed debug info contents.
- `p.change_file(...)`: Rewrites fixtures in loops to validate multiple option encodings and environment propagation.

The key behavioral data structures are:

- `trim-paths` values: `"none"`, `"macro"`, `"diagnostics"`, `"object"`, `"all"`, booleans, and arrays.
- Source categories: workspace path, path outside workspace, registry, git, generated `OUT_DIR` sources, and rust source remapping.
- Expected remap flags: `--remap-path-scope=...` and `--remap-path-prefix=...`.

## Control Flow

The suite is organized in layers:

1. Gating tests:
   - `gated_manifest` and `gated_config_toml` ensure manifests/configs reject `trim-paths` without the feature gate.
2. Option-shape tests:
   - `release_profile_default_to_object`, `one_option`, `multiple_options`, and `profile_merge_works` validate defaults, scalar/array forms, and inherited profile override behavior.
3. Source-remapping tests:
   - `registry_dependency`, `registry_dependency_with_build_script_codegen`, `git_dependency`, `path_dependency`, and `path_dependency_outside_workspace` run code that prints `file!()` so the remapped path becomes observable at runtime.
4. Diagnostics/debug info tests:
   - `diagnostics_works` checks warning path sanitization.
   - `object_works_helper` builds once without trimming and once with trimming, then inspects binary debug info to ensure local/registry paths disappear after trimming.
5. Build/rustdoc integration:
   - `custom_build_env_var_trim_paths` checks `CARGO_TRIM_PATHS` passed to build scripts.
   - Disabled debugger tests document intended downstream debugger compatibility.
   - `rustdoc_without_diagnostics_scope` and `rustdoc_diagnostics_works` show that rustdoc diagnostics need the diagnostics scope specifically.

The file uses loops heavily for compact coverage:

- `one_option` iterates over allowed single values plus `"none"`.
- `custom_build_env_var_trim_paths` iterates through TOML encodings and expected environment strings.
- `object_works_helper` is invoked through target-specific submodules and split-debuginfo permutations.

## Dependencies

- Internal harness imports from `crate::prelude::*`.
- `cargo_test_support::{basic_manifest, git, paths, project, str}` and `cargo_test_support::registry::Package`.
- External host tools in conditional tests: `nm`, `readelf`, `strings`, and disabled references to `lldb`/`cdb`.
- `memchr::memmem::find` inside debug-info inspection checks.
- Rust/Cargo nightly feature gating and unstable rustdoc/rustc remap support.

## Integration Points

- Verifies Cargo translates profile configuration into concrete `rustc` remap flags.
- Covers integration with dependency source handling:
  - crates.io-style registry sources map to stripped registry roots,
  - git checkouts map to checkout-relative identifiers,
  - workspace paths usually map to `.`,
  - outside-workspace paths map to package-version display roots.
- Confirms build-script consumers observe the resolved trim-paths setting via `CARGO_TRIM_PATHS`.
- Validates that rustdoc participates differently depending on whether diagnostics remapping is requested.
- Connects Cargo behavior to downstream binary/debug-info consumers rather than limiting validation to command-line flags.

## Risks

- This suite is platform-sensitive. Debug info inspection logic differs by OS and depends on host tools existing and behaving consistently.
- Many tests are explicitly tied to nightly or unstabilized compiler features; stabilization timelines or flag changes will ripple into expected output.
- Runtime `file!()` expectations assume stable remapping conventions for registry, git, and path sources. Storage-layout changes in Cargo home directories can affect them.
- Some debugger-related scenarios are disabled, which documents known gaps but means those regressions are not actively covered.
- `object_works_helper` currently tolerates some bootstrap-related exceptions, noted by TODO comments, so debug-info guarantees are not fully enforced in every dimension.

## Test and Build Signals

- Positive signals:
  - Verbose `rustc` lines include the expected `--remap-path-scope` and `--remap-path-prefix` arguments.
  - Runtime output from `file!()` shows sanitized source paths for registry/git/path/generated files.
  - Debug-info scanners stop finding package-root or registry-root bytes after trimmed builds.
  - `CARGO_TRIM_PATHS` matches the normalized option string seen by build scripts.
- Failure signals:
  - Ungated use yields parse/config errors with `feature 'trim-paths' is required`.
  - `trim-paths = "none"` must suppress remap flags entirely.
  - `rustdoc_without_diagnostics_scope` intentionally shows untrimmed diagnostic paths, while `rustdoc_diagnostics_works` expects trimmed display paths.

This file is both a parser/flag translation suite and an end-to-end observability suite for path sanitization.
