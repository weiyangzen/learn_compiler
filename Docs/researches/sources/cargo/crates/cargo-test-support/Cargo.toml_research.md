# Research: sources/cargo/crates/cargo-test-support/Cargo.toml

## Purpose
Defines Cargo’s large test-support crate, including dependencies for filesystem fixtures, process control, git and registry simulation, container helpers, snapshot assertions, and Windows-specific path handling.

## Important APIs/Data Structures
- Manifest metadata describes the crate as the testsuite framework for Cargo.
- Dependency list signals the crate’s role as a broad integration-test harness rather than a narrow utility library.
- Windows-only `windows-sys` feature selection is scoped to filesystem support.

## Control Flow
- Cargo resolves this manifest to build a normal library plus its build script.
- Dependencies such as `snapbox`, `git2`, `tar`, `flate2`, `pasetors`, and `serde_json` support distinct submodules like compare, git, publish, and registry.
- `cargo-test-macro` is pulled in as a sibling dependency and then re-exported from the crate root.

## Dependencies
- Core helpers: `anyhow`, `cargo-util`, `snapbox`, `walkdir`, `glob`, `regex`, `itertools`
- Packaging/registry helpers: `flate2`, `tar`, `serde`, `serde_json`, `toml`, `crates-io`, `pasetors`, `time`, `url`
- Git/filesystem helpers: `git2`, `filetime`
- Windows-specific: `windows-sys` with `Win32_Storage_FileSystem`

## Integration Points
- The source tree modules under `src/` map closely to the manifest dependencies.
- The crate is designed to be paired with the `cargo-test-macro` proc macro.
- The build script feeds compile-time environment into `src/cross_compile.rs`.

## Risks
- This manifest anchors a large transitive dependency graph; version skew or feature misconfiguration can ripple across many test helpers.
- The explicit MSRV is important because this crate uses newer std features like `LazyLock`.

## Test/Build Signals
- The breadth of dependencies is itself a build signal: failures here tend to break large portions of Cargo’s integration test harness.
- Platform-specific dependency gating suggests cross-platform CI coverage is expected.
