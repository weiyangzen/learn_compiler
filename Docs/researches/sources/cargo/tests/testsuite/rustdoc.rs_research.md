# Research: sources/cargo/tests/testsuite/rustdoc.rs

## Purpose
This file is the primary regression suite for `cargo rustdoc`. It validates basic documentation builds, unstable output-format handling, JSON output generation, argument forwarding to rustdoc, package selection, target-specific doc builds, and correct behavior when the documented crate name collides across packages or versions.

## Important APIs/data structures
- `project()`: creates minimal library, binary, dependency, and multi-version layouts for doc generation.
- `basic_manifest` and `cross_compile::alternate()`: support dependency and cross-target scenarios.
- `cross_compile_disabled()`: guard that skips the target-specific doc test when the environment cannot cross compile.
- `fs::read_to_string(...)`: used in the JSON same-name/different-version case to validate generated output contents directly.
- `masquerade_as_nightly_cargo(&["rustdoc-output-format"])`: unlocks unstable `--output-format` coverage.

## Control flow
- The file opens with the baseline path: `cargo rustdoc -v` on a simple library and an assertion on the emitted rustdoc command plus generated HTML index.
- It then divides output-format behavior into stable rejection, nightly-enabled JSON success, nightly invalid-format rejection, and the requirement that `--output-format` must be paired with `-Z unstable-options`.
- Argument-passthrough tests verify that trailing `--` flags are appended to rustdoc invocations for both library and binary packages.
- Dependency tests distinguish between documenting the root package with a local dependency and documenting only a dependency package via `-p`.
- Additional cases cover name selection (`rustdoc` should pick the library when both lib and bin share the package name), feature activation, proc-macro crate typing, and explicit `--target` path/layout changes.
- A workspace glob rejection test mirrors behavior seen in other command suites, ensuring `cargo rustdoc` does not support glob package selection.
- The closing test is more specialized: when two path dependencies share the same package name `dep` but different versions, `cargo rustdoc -p dep@<ver>` must document the selected package, overwrite `target/doc/dep.json`, and preserve freshness when switching back.

## Dependencies
- `std::fs` for direct inspection of generated JSON artifacts.
- Internal prelude, `str!` snapshots, and cross-compile utilities.
- Nightly feature gates for unstable output-format behavior.

## Integration points
- Cargo-to-rustdoc command construction for HTML and JSON output.
- Nightly feature gating and unstable flag validation.
- Dependency/unit selection through `-p`, including version-qualified package specs.
- Target-directory layout differences for cross-target docs and the new build-dir layout.
- Feature resolution and proc-macro metadata propagation into rustdoc invocations.

## Risks
- The suite snapshots generated rustdoc command lines, so changes in flag order or output paths can create wide churn.
- JSON output tests are tied to unstable plumbing and may need updates if rustdoc changes where temporary outputs are staged.
- Version-qualified package selection is subtle; if package-spec parsing changes, the same-name/different-version test will catch it.
- Cross-target doc paths depend on environment support and target-dir conventions, both of which can shift during build-system refactors.

## Test/build signals
- Success is primarily asserted through `[DOCUMENTING]`, `[RUNNING] \`rustdoc ...\``, and `[GENERATED]` lines.
- Stable-vs-nightly behavior is confirmed through exact rejection messages and status codes.
- Artifact existence/content checks such as `foo.json` and `dep.json` provide stronger signals than stderr alone for JSON modes.
- The final freshness check uses `[FRESH] dep v1.0.0` to show Cargo reuses the correct doc unit after switching versions.
