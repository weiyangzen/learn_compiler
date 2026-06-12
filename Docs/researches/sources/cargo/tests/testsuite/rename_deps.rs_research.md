# Research: sources/cargo/tests/testsuite/rename_deps.rs

## Purpose
This file validates Cargo's dependency renaming semantics, especially how `package = "..."` interacts with registry, git, and path dependencies, how renamed dependencies affect features and crate linkage, and how renaming feeds into fingerprinting and error reporting. It is effectively the regression suite for "one package, many local dependency names" behavior.

## Important APIs/data structures
- `Package` and `registry::alt_init()` build registry-side fixtures, while `git::repo(...)` and `project()` create git and path sources used in mixed-source rename tests.
- `basic_manifest()` is reused for quick package manifests where the package name is more important than custom metadata.
- `paths::root()` provides stable workspace locations for git fixture repositories.
- Output assertions use `with_stderr_data(...)` to pin down rename-related diagnostics, especially duplicate-name conflicts and fingerprint invalidation messages.

## Control flow
- `rename_dependency()` and `rename_with_different_names()` establish the baseline: a package can be imported under another dependency name, and its crate target name can differ again from both package and dependency identifiers.
- `lots_of_names()` is the most integrative case. It creates a single logical package name `foo` from five sources/names at once: default registry, renamed registry dependency, alternate registry dependency, git dependency, and path dependency. The test proves Cargo can wire all extern crates correctly in one compilation unit.
- `rename_and_patch()` checks that a renamed dependency still participates in `[patch.crates-io]` resolution using the original package identity rather than the local dependency alias.
- `rename_twice()` covers the invalid case where the same resolved crate enters the graph multiple times under different names for one package, which Cargo rejects explicitly.
- `rename_affects_fingerprint()` checks incremental correctness: after changing the dependency name from `foo` to `bar`, Cargo must mark the package dirty and rebuild rather than treating the build graph as unchanged.
- The final tests cover secondary effects: doctest invocation should pass both renamed externs, feature activation should still use the local dependency key correctly, feature declarations that incorrectly refer to the underlying package name should fail, and dash-containing dependency keys should map to underscore crate names as usual.

## Dependencies
- Internal harness dependency: `crate::prelude::*`.
- Test support: `git`, `paths`, `registry::{self, Package}`, `basic_manifest`, `project`, and `str`.
- The file depends on Cargo's compiler/fingerprint pipeline enough to observe `[DIRTY]` output and rustdoc doctest command lines, even though it is housed under testsuite rather than compiler internals.

## Integration points
- Exercises manifest parsing for renamed dependencies across registry, alternate registry, git, and path sources.
- Exercises resolver/package identity rules, especially the distinction between dependency key, package name, and produced crate name.
- Exercises the fingerprint/build graph layer by asserting a rename changes rebuild inputs.
- Exercises doctest and feature plumbing, which are common secondary regressions when rename support is added only in the main compilation path.

## Risks
- Rename behavior sits at the boundary between manifest keys and package identities, so regressions often appear as confusing "crate not found" or feature-resolution issues rather than obvious parser failures.
- The doctest and fingerprint tests are sensitive to incidental output changes in rustdoc and Cargo's verbose logging.
- `features_not_working()` demonstrates an easy user pitfall: features must reference the dependency key, not the underlying package name. If Cargo error messages around that change, this file needs coordinated updates.

## Test/build signals
- Positive signals are successful `build`, `build -v`, and `test -v` runs with renamed dependencies pulled from different source kinds.
- Failure signals include the duplicate-name error in `rename_twice()`, the dirty-fingerprint rebuild followed by `E0463` in `rename_affects_fingerprint()`, and the manifest parse failure for a feature that references `p1` incorrectly.
- The doctest signal is especially concrete: the rustdoc command line must include separate `--extern` entries for both the original and renamed views of the same package.
