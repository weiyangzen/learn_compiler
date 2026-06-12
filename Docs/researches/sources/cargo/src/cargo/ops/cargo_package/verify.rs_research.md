# Research: sources/cargo/src/cargo/ops/cargo_package/verify.rs

## Purpose
Implements post-packaging verification for `cargo package` and publishing dry runs. It unpacks a generated `.crate`, compiles it in an ephemeral workspace, and ensures build scripts did not mutate the packaged source tree.

## Important APIs/Data Structures
- `run_verify` is the main verifier.
- `hash_all` fingerprints every file, symlink, and directory under the unpacked crate except the top-level `target` directory.
- `report_hash_difference` turns pre/post-build fingerprint drift into a user-facing diff summary.

## Control Flow
`run_verify` seeks the tarball to the start, inflates it into `target/package/<name>-<version>`, creates a `PathSource` and root package from the unpacked contents, hashes the tree, constructs an ephemeral `Workspace`, overlays the temporary registry if present, and invokes `ops::compile_with_exec` using build options derived from the original package request. After compilation it hashes the directory again and errors if any paths changed, were added, or were removed outside `OUT_DIR`.

## Dependencies
- Archive handling: `flate2::read::GzDecoder`, `tar::Archive`.
- Build pipeline: `Workspace::ephemeral`, `BuildConfig`, `ops::compile_with_exec`, `DefaultExecutor`.
- Source/loading: `PathSource`, `SourceId`, `Package`.
- Hashing and filesystem traversal: `walkdir`, `util::hex`, path helpers.

## Integration Points
- Called from `cargo_package::do_package` after tarball creation.
- Reuses the original build directory to benefit from existing artifacts while isolating sources in an ephemeral workspace.
- Honors temporary registry overlays so local workspace packages can still resolve during verification.

## Risks
- Verification is compile-based, so expensive dependency graphs or platform-specific build failures surface here even when archive creation itself succeeded.
- The mutation detector intentionally treats any source-tree drift as an error; unconventional build scripts or proc macros that rewrite inputs will fail verification.
- The unpack target path is deterministic, so stale directories are explicitly removed first to avoid cross-run contamination.

## Test/Build Signals
This file is itself a build signal generator. Successful verification means the archive compiles and remains source-stable; failures point to compile errors, resolver issues, or source mutations with explicit changed/added/removed path lists.
