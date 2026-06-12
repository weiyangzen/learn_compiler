# Research: sources/cargo/src/cargo/core/compiler/build_context/target_info.rs

## Purpose
This file centralizes Cargo's target-platform discovery. It queries `rustc` to learn target `cfg`s, sysroot paths, split-debuginfo support, supported crate-output filename shapes, and optional `build-std` metadata. `RustcTargetData` then caches that information for the host and every target `CompileKind` seen in the build.

## Important APIs/data structures
- `TargetInfo`: per-target cache containing `cfg`, `supports_std`, split-debuginfo support, sysroot locations, and cached crate-type filename prefixes/suffixes.
- `FileFlavor`: classifies rustc outputs as `Normal`, `Auxiliary`, `Linkable`, `Rmeta`, `DebugInfo`, `Sbom`, or `DocParts`.
- `FileType`: models one concrete emitted filename pattern and provides `output_filename`, `uplift_filename`, `new_rmeta`, and `output_prefix_suffix`.
- `TargetInfo::new`: expensive probe entrypoint that runs `rustc --print=...` and derives all target facts.
- `TargetInfo::rustc_outputs` / `calc_rustc_outputs`: maps `CompileMode` and `TargetKind` to expected `FileType`s, including synthetic `.rmeta` and debug-sidecar outputs.
- `RustcTargetData`: top-level cache keyed by host/target `CompileKind`, with helpers such as `merge_compile_kind`, `dep_platform_activated`, `cfg`, `info`, and `target_config`.
- `extra_args` plus `rustflags_from_env` / `rustflags_from_target` / `rustflags_from_host` / `rustflags_from_build`: resolve rustflags/rustdocflags precedence for host and target compilation.

## Control flow
`TargetInfo::new` starts by computing extra rustflags for the requested kind, then runs a composite `rustc` probe that asks for file names, sysroot, split-debuginfo values, a delimiter crate-name, and `cfg`s. It parses crate-type support line by line, derives `sysroot_target_libdir`, filters user-specific cfgs like `proc_macro`, and then recomputes rustflags once cfg information is known. The file explicitly handles the mutual dependency between cfg-based config matching and rustflags with at most two fixed-point iterations, warning if convergence is not reached.

If `-Zbuild-std` is active, it performs a second unstable `--print=target-spec-json` query and extracts `metadata.std` into `supports_std`. Once instantiated, later calls to `file_types` lazily discover crate-type prefix/suffix pairs and synthesize platform-specific side artifacts such as Windows import libraries, Emscripten `.wasm` companions, `.dSYM`, `.pdb`, and `.dwp` files. `rustc_outputs` branches by `CompileMode`: build mode delegates to `calc_rustc_outputs`, test mode forces bin-like outputs, check mode emits only `.rmeta`, and doc/run-custom-build modes are rejected. `RustcTargetData::new` builds host state first, conditionally mirrors host-as-target state for `target-applies-to-host=false`, then merges all requested/default/artifact-derived compile kinds into the caches.

## Dependencies
- Cargo compiler model types: `CompileKind`, `CompileMode`, `CompileTarget`, `CrateType`, `TargetKind`, `Dependency`, `Package`, `Workspace`.
- Configuration/environment helpers: `GlobalContext`, `TargetConfig`, `StringList`, `apply_env_config`.
- Rustc integration: `Rustc`, `ProcessBuilder`, `cargo_platform::{Cfg, CfgExpr}`.
- Serialization/parsing helpers: `serde::Deserialize`, `InternedString`, `anyhow`.

## Integration points
- `build_runner/compilation_files.rs` depends on `TargetInfo::rustc_outputs` and `FileType` naming rules to predict output artifacts and collisions.
- `compilation.rs` consumes `sysroot_target_libdir` through `BuildContext.target_data`.
- Dependency platform activation is decided via `RustcTargetData::dep_platform_activated`, which evaluates manifest platform expressions against probed cfgs.
- Linker/runner resolution elsewhere relies on `RustcTargetData::target_config` and `short_name`.
- `build-std` logic uses `supports_std` / `maybe_support_std` and `get_unsupported_std_targets`.

## Risks
- The cfg/rustflags fixed-point loop is intentionally bounded to two passes; pathological configs may still diverge and only produce a warning.
- Crate-type support detection depends on parsing `rustc` output and error text, which is brittle against compiler-output shape changes.
- JSON target fingerprinting reads target-spec contents, which is correct for cache invalidation but can add filesystem overhead.
- `not_user_specific_cfg` currently excludes `proc_macro` but not `debug_assertions`, with a comment noting regression risk.
- Some side-artifact assumptions are target-suffix specific, especially for custom JSON targets.

## Test/build signals
- The file contains multiple comments documenting compatibility hacks and expected behaviors around `target-applies-to-host`, Emscripten, Windows import libraries, and split debug formats.
- Probe work is cached through `Rustc::cached_output`, which is a clear build-performance signal.
- Failure paths are detailed with contextual diagnostics like missing `--print` output and malformed cfg parsing, indicating this code is expected to surface configuration/build-environment issues directly.
