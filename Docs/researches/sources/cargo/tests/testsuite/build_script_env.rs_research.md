# Research: sources/cargo/tests/testsuite/build_script_env.rs

## Purpose
This file tests environment-facing build-script semantics, especially when build scripts declare rerun triggers or emit `rustc-env` values that Cargo later exposes to rustc and the build script itself. It focuses on when environment changes should force rebuilds and what target/profile configuration Cargo materializes as `CARGO_CFG_*` or related variables.

## Important APIs/Data Structures
- `project()` and `basic_manifest(...)` create minimal packages for focused env tests.
- `p.cargo(..)` runs repeated `check` invocations with changing process env or inline `--config` overrides.
- `sleep_ms(1000)` is used where filesystem timestamp separation matters for file-based rerun checks.
- Build script outputs under test include `cargo::rerun-if-env-changed=...` and `cargo::rustc-env=...`.
- Observed environment surfaces include `RUSTC_BOOTSTRAP`, `CARGO_CFG_TARGET_FEATURE`, `CARGO_CFG_TARGET_HAS_ATOMIC`, `CARGO_CFG_UNIX`, `CARGO_CFG_WINDOWS`, and `CARGO_CFG_DEBUG_ASSERTIONS`.

## Control Flow
The file is split into a few focused control-flow families:
1. Rerun logic for `rerun-if-env-changed`, alone and combined with `rerun-if-changed`, by alternating env values and confirming compile vs fresh outcomes.
2. Protection of `RUSTC_BOOTSTRAP`, covering stable, nightly-masqueraded, library, and binary cases, and distinguishing warning vs hard error depending on ambient environment.
3. Visibility of target configuration in build scripts, including target features, paradoxical cfg/rustflags feedback, cfgs with and without explicit values, and verbose command display.
4. Config-originated env changes, where `.cargo/config.toml` or `--config` values count as changes for rerun tracking.
5. Debug assertions/profile interaction, checking both default profiles and explicit profile/build-override settings.

## Dependencies
- Internal harness imports from `crate::prelude::*`.
- `cargo_test_support::{project, basic_manifest, sleep_ms, str}` provides fixture creation, timing, and output matching.
- Some tests are gated by `#[cfg(target_arch = "x86_64")]` or nightly requirements because they depend on target-specific cfg exposure.

## Integration Points
- Exercises Cargo's build-script fingerprinting for environment-derived invalidation.
- Verifies integration between config-layer env definitions (`[env]` and `--config`) and build-script rerun tracking.
- Connects build-script output to rustc stability policy by preventing self-enabled `RUSTC_BOOTSTRAP`.
- Confirms Cargo forwards target cfgs and profile-derived debug-assertion state consistently into build-script execution.

## Risks
- Rerun tests are intentionally stateful across multiple Cargo invocations; subtle caching or fingerprint format changes can alter expected compile/fresh transitions.
- `cfg_paradox` documents a self-referential configuration edge case with no perfect answer; future policy changes may require revisiting the expected warning.
- `RUSTC_BOOTSTRAP` behavior is politically and semantically sensitive because it enforces a stability boundary.
- Target-cfg assertions depend on host architecture and unstable cfg exposure, which can vary across toolchains.

## Test/Build Signals
- Repeated-run assertions provide direct evidence that Cargo tracks env changes rather than just file mtimes.
- Error and warning matching around `RUSTC_BOOTSTRAP` gives high-signal coverage of a critical safety rule.
- Verbose-mode checks confirm that visible command lines and emitted warnings stay aligned with the internal env seen by the build script.
- Profile/debug-assertions tests ensure both compile-time `cfg!(debug_assertions)` and runtime `CARGO_CFG_DEBUG_ASSERTIONS` remain coherent under profile overrides.
