# Research: sources/cargo/src/cargo/core/compiler/compilation.rs

## Purpose
This file defines the result object Cargo returns from a compilation and the process-construction helpers used to run rustc, rustdoc, build scripts, tests, and target executables in the correct environment.

## Important APIs/data structures
- `Doctest`: captures one `rustdoc --test` invocation, including args, linker, build-script metadata IDs, and env.
- `UnitOutput`: identifies a built test/binary/cdylib plus its runtime env and related build-script metadata.
- `Compilation<'gctx>`: build result and process factory containing outputs, root/deps directories, native library paths, build-script env, doctests, rustdoc merge fingerprints, runners, linkers, and lint-warning count.
- `Compilation::{rustc_process,rustdoc_process,host_process,target_process}`: public process builders for major execution contexts.
- `fill_env`: central environment assembly for both compiler tools and runtime processes.
- Helper functions `fill_rustc_tool_env`, `get_sysroot_target_libdir`, `target_runner`, `target_linker`, and `explicit_host_kind`.

## Control flow
`Compilation::new` snapshots the base rustc processes from `BuildContext`, resolves configured runners and linkers for every requested kind plus `Host`, and explicitly inserts a host-as-target entry when `target-applies-to-host=false` but host compilation is still requested. It also caches `sysroot_target_libdir` for all known compile kinds.

Process creation then layers context-specific behavior. `rustc_process` picks the primary-unit override, workspace wrapper, or default rustc process, adds unit-specific env like `CARGO_CRATE_NAME`, and funnels everything through `fill_env`. `rustdoc_process` builds a fresh rustdoc command, adds `--crate-type` entries, enables argfile retry, and also uses `fill_env`. `host_process` and `target_process` optionally wrap commands with configured runners and then share the same environment assembly path.

`fill_env` is the critical integration point. For compiler tools it sets host deps paths and, for rustdoc, native library search paths because doctests execute code. For runtime processes it prepends root outputs, target deps outputs, and usually sysroot target libdirs. It merges prior dynamic library paths, preserves macOS fallback semantics, applies build-script-derived `extra_env`, sets `CARGO`, package identity/version env vars, manifest metadata env vars, working directory, and global env config.

## Dependencies
- Compiler-planning types: `BuildContext`, `CompileKind`, `CompileTarget`, `Unit`, `UnitHash`, `RustdocFingerprint`.
- Cargo core model: `Package`.
- Platform/process helpers: `ProcessBuilder`, `paths`, `CfgExpr`, `GlobalContext`, `apply_env_config`.
- Target probing comes from `bcx.target_data`.

## Integration points
- `build_runner/mod.rs` populates `Compilation` fields like `tests`, `binaries`, `cdylibs`, `extra_env`, and `to_doc_test`.
- `custom_build.rs` uses `host_process` for running build scripts and later relies on `extra_env`/native dirs for propagation.
- Test and run commands depend on `target_process` and configured `runner` resolution.
- Linker configuration comes from target/host config and cfg-matched config tables, which ties this file directly to target-data probing.

## Risks
- Search-path construction is order-sensitive; wrong ordering can load system or stale libraries before build outputs.
- `target-applies-to-host=false` adds explicit host-target handling in multiple places, making host/target config separation easy to regress.
- Build-script environment injection is keyed by `UnitHash`; mismatched metadata will silently alter runtime/compiler envs.
- `rustdoc --test` requires special-case library-path handling because compile and execution phases are combined.

## Test/build signals
- The code contains explicit diagnostics when target specs required by dependencies are missing, which is a direct build-failure path.
- MacOS fallback library handling and cfg-based runner/linker conflict detection point to platform-sensitive behavior that should be regression-tested.
- `lint_warning_count` and rustdoc merge fingerprint storage show this file is part of build-result accounting, not just process launching.
