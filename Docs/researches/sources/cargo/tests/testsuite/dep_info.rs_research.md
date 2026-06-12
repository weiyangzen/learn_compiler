# Research: sources/cargo/tests/testsuite/dep_info.rs

## Purpose
This file validates dep-info generation and freshness behavior for Cargo outputs and fingerprint metadata. It covers ordinary `.d` files, relative dep-info paths, binary-dependency tracking, registry-vs-local source treatment, canonicalized target directories, and edge cases around package-root path recording.

## Important APIs/Data Structures
- `p.bin(...).with_extension("d")`, `p.example_lib(...).with_extension("d")`: resolve the dep-info sidecar expected for built artifacts.
- `p.read_file(...)`, `assert_e2e()`, `assert_deps`, `assert_deps_contains`: inspect and structurally validate dep-info contents.
- `FileTime::from_last_modification_time(...)`: ensures Cargo does not rewrite unchanged dep-info files.
- `Package::new(...).publish()`: sets up registry dependencies used to distinguish local vs registry tracking.
- `rustc_host()` and `-Z binary-dep-depinfo`: drive the host-target relative-path tests and binary dependency recording.
- `paths::{get_lib_prefix, get_lib_extension}`: normalize proc-macro artifact naming across platforms.

## Control Flow
The early tests verify basic `.d` creation for binaries and example crate types, plus correct path recording for inputs under `target/`. The middle section focuses on freshness and relative dep-info entries, especially for workspaces and proc-macro/build-dependency graphs under `-Z binary-dep-depinfo`. The later tests assert that registry dependency source files are not tracked like local files, that canonicalized target symlinks still generate correct relative paths, and that package-root references from build scripts or proc macros are emitted without trailing separators.

## Dependencies
- `crate::prelude::*` for harness facilities.
- `cargo_test_support::{project, basic_manifest, basic_bin_manifest, main_file, rustc_host, paths}`.
- `cargo_test_support::compare::assert_e2e` and helper assertions `assert_deps`, `assert_deps_contains`.
- `cargo_test_support::registry::Package` for published crates.
- `filetime::FileTime` and `std::path::Path` for filesystem-sensitive checks.

## Integration Points
This suite validates Cargo's dep-info writer, fingerprint format, dirty-check logic, proc-macro and build-script dependency recording, and the unstable binary-dependency dep-info feature. It also touches symlink/canonical path handling and the contract between rustc-emitted dependency information and Cargo's own rebuild detection.

## Risks
Dep-info is easy to regress because it mixes path normalization, platform differences, rustc output shape, and Cargo-specific freshness logic. Over-tracking registry sources can cause unnecessary rebuilds, while under-tracking local/generated inputs can make builds incorrectly fresh. The package-root tests also guard against malformed dep lines that can subtly poison incremental rebuild detection.

## Test/Build Signals
Signals include existence of `.d` files next to binaries/examples, exact or pattern-based dep-info entries referencing source files and dependency artifacts, unchanged modification timestamps after no-op rebuilds, `[FINISHED]` freshness on repeated builds, and `[DIRTY]` or rebuild triggers when tracked inputs change. Failure cases appear as missing dep-info files, unexpected registry source tracking, or malformed dep lines around package-root paths.
