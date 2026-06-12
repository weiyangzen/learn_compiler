# Research: sources/cargo/build.rs

## Purpose
This build script prepares generated artifacts and embedded metadata for the main Cargo crate. It injects commit information, packages manpages into a deterministic tarball, embeds a Windows manifest for the `cargo` binary when applicable, and exports the host target triple.

## Important APIs/Data Structures
- `CommitInfo` holds `hash`, `short_hash`, and `date`.
- `commit_info_from_git` shells out to `git log -1`.
- `commit_info_from_rustc_source_tarball` reads a fallback `git-commit-info` file used in Rust source tarballs.
- `compress_man` writes `man.tgz` in `OUT_DIR` using `flate2::GzBuilder` and `tar::Builder`.
- `windows_manifest` emits linker args for `cargo` specifically when building for Windows MSVC.

## Control Flow
- `main` runs `commit_info`, `compress_man`, `windows_manifest`, then reads `TARGET` and exports it as `RUST_HOST_TARGET`.
- `commit_info` first honors `CFG_OMIT_GIT_HASH`, then prefers live git metadata and falls back to the tarball metadata file, finally emitting `cargo:rustc-env=*` lines when data exists.
- `compress_man` walks manpage source directories, sorts files for determinism, adds `rerun-if-changed` directives, and writes a reproducible gzip-compressed tar archive.
- `windows_manifest` checks `CARGO_CFG_TARGET_OS` and `CARGO_CFG_TARGET_ENV` and emits MSVC linker directives only for Windows/MSVC builds.

## Dependencies
- Depends on `git` being available for in-repo builds unless the tarball metadata file is present.
- Uses `flate2` and `tar`, matching the root manifest's build dependencies.
- Reads manpage sources from `src/etc/man` and `src/doc/man/generated_txt`.

## Integration Points
- Feeds compile-time environment variables consumed by the main Cargo crate for version reporting.
- Supplies packaged manpages to the build output.
- Connects Rust distribution tarball conventions with Cargo's version metadata logic.

## Risks
- Uses aggressive `unwrap` handling throughout, so missing directories or malformed metadata hard-fail the build.
- Git absence is tolerated only when a tarball metadata file exists; otherwise version metadata is silently omitted.
- Windows linker directives are emitted with binary-specific scoping, so renaming the `cargo` bin target would require coordinated updates.

## Test/Build Signals
- Any failure here is a build-time failure for the main Cargo crate.
- `rerun-if-changed` and `rerun-if-env-changed` emissions define rebuild sensitivity for manpage and git metadata updates.
