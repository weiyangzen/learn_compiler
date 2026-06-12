# Research: sources/cargo/src/cargo/ops/cargo_uninstall.rs

## Purpose
Implements `cargo uninstall`, removing installed binaries and synchronizing Cargo’s installation metadata.

## Important APIs/Data Structures
- `uninstall` is the public entry point for multi-spec handling.
- `uninstall_one`, `uninstall_cwd`, and `uninstall_pkgid` cover spec-based, cwd-based, and resolved-package removal flows.
- Uses `InstallTracker` plus shared helpers from `common_for_install_and_uninstall`.

## Control Flow
`uninstall` first rejects the redundant combination of multiple specs plus explicit `--bin` filtering. It resolves the installation root, then either uninstalls one spec, infers the current package from the cwd when no specs are given, or loops over multiple specs and accumulates per-spec success/failure while printing individual errors and a final summary status.

`uninstall_one` loads the install tracker, resolves the requested spec against installed package IDs, and delegates to `uninstall_pkgid`. `uninstall_cwd` builds a path source from the current directory, selects the root package, and uninstalls it. `uninstall_pkgid` validates metadata integrity and binary existence, normalizes `--bin` names with the platform executable suffix, checks that requested bins belong to the package, removes each file from disk, and updates both tracker formats through `remove_bin_then_save`.

## Dependencies
- Shared install helpers: `resolve_root`, `path_source`, `select_pkg`, `InstallTracker`.
- Package identity types: `PackageId`, `PackageIdSpec`, `PackageIdSpecQuery`, `SourceId`.
- Filesystem abstraction: `Filesystem`.

## Integration Points
- Uses the same install metadata store as `cargo install`, so uninstall correctness depends on tracker synchronization.
- Supports package inference from the current working directory for local-path workflows.

## Risks
- Tracker corruption is surfaced as hard errors when expected binaries are missing on disk.
- Multi-spec mode continues after failures and then emits a summary error, so callers must inspect both per-item messages and the final status.
- Platform suffix normalization means `--bin foo` and `--bin foo.exe` converge, which is correct but easy to overlook when debugging.

## Test/Build Signals
Positive signals are successful tracker load, package/spec resolution, binary-file removal, and metadata save. The code explicitly reports partial success in multi-spec mode and then returns an aggregate failure if any package failed.
