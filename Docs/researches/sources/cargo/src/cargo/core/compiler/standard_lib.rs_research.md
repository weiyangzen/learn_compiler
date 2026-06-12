# Research: sources/cargo/src/cargo/core/compiler/standard_lib.rs

## Purpose
This file implements Cargo's `-Zbuild-std` support at the dependency-planning layer. It resolves the standard library workspace, decides which std crates are needed, and manufactures root `Unit`s for those crates across requested compile kinds.

## Important APIs/data structures
- `resolve_std(...)`: resolves the sysroot `library` workspace and returns `PackageSet`, `Resolve`, and `ResolvedFeatures`.
- `generate_std_roots(...)`: creates root `Unit` lists keyed by `CompileKind`.
- `std_crates(...)`: computes the closure of required standard crates, including implicit additions like `core`, `alloc`, `proc_macro`, or `test`.
- `detect_sysroot_src_path(...)`: locates the `rust-src` component in the sysroot.

## Control flow
`resolve_std` discovers the sysroot source workspace, opens its `Cargo.toml` as a new `Workspace`, disables optional dev dependencies, computes the package specs to resolve, chooses default features for `build-std` unless overridden, and invokes normal workspace resolution machinery with `HasDevUnits::No`.

`generate_std_roots` partitions requested compile kinds into those that may support `std` and those that should only build `core`, then delegates to `generate_roots`. `generate_roots` resolves package IDs by crate name, finds each package's library target, picks `CompileMode::Build`, computes activated features for `FeaturesFor::NormalOrDev`, selects a profile for each compile kind, and interns each resulting `Unit` with `is_std = true`.

`detect_sysroot_src_path` honors the testing override env var `__CARGO_TESTS_ONLY_SRC_ROOT`, otherwise expects the rustup `rust-src` component under `lib/rustlib/src/rust/library` and bails with a `rustup component add rust-src` hint if the lockfile is absent.

## Dependencies
- Unit construction via `UnitInterner`, `IsArtifact`, `CompileKind`, `CompileMode`, `Profiles`, and `RustcTargetData`.
- Workspace and resolution infrastructure: `Workspace`, `PackageSet`, `Resolve`, `ResolvedFeatures`, `CliFeatures`, `ops::resolve_ws_with_opts`.
- Unstable build configuration from `BuildConfig` and `GlobalContext`.

## Integration points
- Feeds `unit_dependencies` by providing extra root units for standard library crates.
- Relies on the same profile and feature-resolution systems used for user packages.
- Encodes host/target-specific rustflags and rustdocflags into the interned std units through `target_data`.

## Risks
- The crate selection logic includes temporary hacks, especially implicit crate expansion and `libtest` heuristics based on root units.
- Multi-target support is explicitly called out as underdesigned in comments, so mixed-target `build-std` behavior may have edge cases.
- The sysroot source discovery path is rigid and rustup-centric; alternative toolchains must emulate that layout or set the test-only override.

## Test/build signals
- Missing `Cargo.lock` under the sysroot source path is the main failure signal and includes a concrete remediation hint.
- The default feature set `panic-unwind`, `backtrace`, and `default` is visible in resolution behavior unless `build_std_features` overrides it.
- `is_std` is set on generated units, which affects later command-line behavior such as unstable bootstrap flags.
