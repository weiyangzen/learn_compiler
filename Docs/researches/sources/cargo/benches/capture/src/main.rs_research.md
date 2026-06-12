# Research: sources/cargo/benches/capture/src/main.rs

## Purpose
This binary captures a real workspace into a compact deterministic archive for Cargo benchmarks. It preserves manifests, lockfile, and VCS metadata while replacing source trees with minimal stubs.

## Important APIs/Data Structures
- `main` parses `-f` as a force flag and treats remaining arguments as workspace roots.
- `capture` drives archive creation for each workspace.
- `copy_manifest` edits parsed `toml::Value` manifests in memory, removing `lib`, `bin`, `example`, `test`, `bench`, `profile`, and `package.default-run`.
- `add_ar_file` constructs deterministic tar headers with fixed mode and mtime.
- `capture_vcs_info` shells out to `git` and emits a `.cargo_vcs_info.json` payload.

## Control Flow
- The tool verifies the destination `workspaces` directory exists adjacent to the crate.
- For each input workspace, it canonicalizes the path, determines the archive name, enforces overwrite policy, and optionally captures VCS metadata.
- It uses `cargo_metadata` with all features enabled to enumerate workspace packages, then copies only local-package manifests into the archive after stripping target declarations and adding empty `src/lib.rs` placeholders.
- If the root is a virtual workspace, it archives the root `Cargo.toml` separately.
- Finally, it includes the original `Cargo.lock`, finishes the tarball, and reports the created archive on stderr.

## Dependencies
- Depends on `git` for repository cleanliness checks, origin URL discovery, and commit ID capture.
- Depends on `cargo_metadata` for accurate workspace traversal.
- Uses `flate2`, `tar`, and `toml` to build deterministic compressed archives.

## Integration Points
- Produces the `.tgz` workspace corpus consumed by `benchsuite::Fixtures::unpack_workspaces`.
- The VCS metadata format matches Cargo's `.cargo_vcs_info.json` expectations.

## Risks
- The tool panics on many environmental problems: missing `Cargo.toml`, dirty repos without `-f`, absent `Cargo.lock`, or metadata failures.
- Splitting git commands on whitespace is simple but brittle if a future command needs quoted arguments.
- Replacing all source trees with empty `src/lib.rs` stubs is intentional for performance fixtures, but it means the archives are only suitable for metadata-oriented benchmarks.

## Test/Build Signals
- CI compile-checks the tool through `cargo check -p capture`.
- A successful capture run indicates current workspace manifests can be reduced and archived deterministically.
