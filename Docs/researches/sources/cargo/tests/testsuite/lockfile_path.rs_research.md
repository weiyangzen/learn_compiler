# Research: sources/cargo/tests/testsuite/lockfile_path.rs

## Purpose
This file tests the `resolver.lockfile-path` configuration override. It proves that Cargo can read and write a lockfile at an alternate path, follow symlinked directories and files correctly, reject broken or looping symlink destinations, preserve alternate-path behavior across multiple subcommands, and intentionally ignore the override for `cargo install`.

## Important APIs and Data Structures
The suite uses a small helper `make_project() -> ProjectBuilder` plus constants `VALID_LOCKFILE` and `LIB_TOML`. It depends on `project()`, `basic_bin_manifest`, `RegistryBuilder`, `Package`, `assert_e2e`, `assert_has_installed_exe`, and `symlink_supported()`. The main configuration input is `--config resolver.lockfile-path='...'`.

## Control Flow
Early tests cover creation, reading, and override precedence versus a broken root `Cargo.lock`. The middle section focuses on path handling: symlinked directories, symlinked lockfiles, broken symlinks, and symlink loops. Later tests fan out to subcommands like `add`, `clean`, `fix`, `publish`, `remove`, `package`, and nightly `run -Zscript`, asserting which commands should honor the alternate path and whether packaged artifacts preserve the pinned lockfile content. A dedicated test confirms that `cargo install --locked` ignores the caller's `resolver.lockfile-path` and instead uses the published crate's own lockfile.

## Dependencies
This file depends on the testsuite prelude, filesystem access via `std::fs`, registry helpers, install assertions, `assert_e2e`, and nightly `script` support for one test. It also relies on path canonicalization and lockfile routing deep inside Cargo.

## Integration Points
The file connects config parsing to almost every command path that reads or writes a lockfile. It also validates how lockfile relocation interacts with symlink resolution, packaging, publish/install semantics, and script-mode embedded manifests.

## Risks
Path-routing bugs here can produce silent lockfile corruption or incorrect reproducibility behavior. Symlink semantics are platform-sensitive, so these tests are especially fragile on filesystems with different link handling. The install exception is also policy-heavy: changing it would alter security and reproducibility expectations for installed crates.

## Test/Build Signals
Signals include existence checks on the alternate lockfile path, absence of a root `Cargo.lock`, exact packaged-lockfile equality, successful installed executable checks, and explicit status-101 errors for bad paths or invalid template variables. The file gives both filesystem and command-output evidence.
