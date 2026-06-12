# Research: sources/cargo/src/cargo/core/compiler/output_depinfo.rs

## Purpose
This file generates Cargo-owned `.d` dep-info files for final output artifacts so external build systems can determine when Cargo itself must be rerun. It expands rustc's dep-info with build-script `rerun-if-changed` inputs and transitive local path dependencies.

## Important APIs/data structures
- `render_filename(...)`: normalizes and stringifies paths, optionally relative to `build.dep-info-basedir`, and escapes spaces for `.d` syntax.
- `add_deps_for_unit(...)`: recursive collector of transitive dependency paths for one `Unit`.
- `output_depinfo(...)`: public entry point that writes or removes `.d` files for linked outputs.
- Uses `BTreeSet<PathBuf>` for deterministic dependency ordering and `HashSet<Unit>` to avoid revisiting units.

## Control flow
`output_depinfo` initializes the dependency set and calls `add_deps_for_unit`. That helper first tries to parse fingerprint-managed rustc dep-info for non-build-script-execution units, then augments the set with `rerun-if-changed` paths from any associated build-script outputs, and finally walks local transitive dependencies via `build_runner.unit_deps(unit)`.

After collection, `output_depinfo` resolves the optional basedir configuration, renders every dependency path, and iterates each output artifact except debug info, auxiliary files, and SBOM files. For hardlinked final outputs it computes the sibling `.d` path, compares existing parsed contents to avoid needless mtime changes, writes the target-to-dependency rule on success, or removes the stale dep-info file on failure.

## Dependencies
- `BuildRunner`, `Unit`, `FileFlavor`, and the `fingerprint` module.
- `cargo_util::paths` for file creation/removal and path normalization.
- Build-script metadata stored in `build_runner.build_script_outputs`.

## Integration points
- Reads dep-info previously translated into Cargo's fingerprint directory by compiler execution.
- Consumes build-script `rerun-if-changed` metadata to make Cargo's external dep-info stricter than raw rustc output.
- Writes alongside hardlinked exported artifacts, making the result visible to external orchestrators rather than only Cargo internals.

## Risks
- Missing fingerprint dep-info is treated as an internal error path; external build integration degrades by deleting output dep-info and causing over-rebuilds.
- Only local dependencies are recursively traversed; registry changes are assumed to be represented indirectly through `Cargo.lock`.
- Path rendering requires UTF-8 conversion and simple space escaping, so unusual filesystem encodings or more complex makefile escaping cases can fail.

## Test/build signals
- Deterministic ordering comes from `BTreeSet`, which is important for golden-file style tests.
- The "don't rewrite identical file" branch preserves mtimes and is an observable freshness signal.
- `debug!` logs missing dep-info cases, and deletion of `.d` on failure is a visible fallback behavior for integration tests.
