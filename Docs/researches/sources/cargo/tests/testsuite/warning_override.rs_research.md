# Research: sources/cargo/tests/testsuite/warning_override.rs

## Purpose
This file is the regression suite for Cargo's `build.warnings` configuration. It checks how Cargo upgrades, suppresses, or preserves compiler and build-script warnings under `warn`, `allow`, and `deny`, including precedence, caching, and `--keep-going` behavior.

## Important APIs/Data Structures
- `make_project_with_rustc_warning` creates a minimal crate with an unused variable to force a rustc warning.
- `tools::wrapped_clippy_driver()` injects a Clippy wrapper to verify non-rustc diagnostic producers still interact correctly with `build.warnings`.
- Command configuration is injected via `--config build.warnings='...'` and `CARGO_BUILD_WARNINGS`.
- Assertions use `with_stderr_data`, `with_status`, and filesystem checks such as `p.bin("foo").is_file()` to detect whether artifacts were uplifted despite denied warnings.

## Control Flow
- Early tests establish baseline semantics: hard rustc errors must still show even when warnings are allowed, Clippy warnings can be elevated to failure, CLI config overrides env config, and unknown enum values fail config parsing.
- `keep_going` explores an important edge: denied warnings in a build script should normally stop artifact uplifting, but `--keep-going` allows subsequent units to build and leave binaries on disk even though Cargo exits with failure.
- `rustc_caching_allow_first` and `rustc_caching_deny_first` ensure warning-mode changes are not masked by cached compiler output.
- The later tests cover "hard" warnings from manifests and build scripts plus `cap-lints` interactions, distinguishing warnings Cargo itself emits from compiler-generated diagnostics.

## Dependencies
- Uses `crate::prelude::*`, `crate::utils::tools`, `cargo_test_support::{Project, cargo_test, project, str}`, and dummy registry publishing for some scenarios.
- Integrates with Cargo config loading, rustc invocation, warning post-processing, build-script plumbing, and Clippy workspace-wrapper support.

## Integration Points
- Couples directly to the compile pipeline and terminal reporter, especially the layer that interprets warning diagnostics after rustc or wrappers return.
- Verifies precedence among CLI config, environment config, and cached build outputs.
- Tests interactions with `cargo fix` suggestions and build-script warning formatting, both of which are user-visible output contracts.

## Risks
- Diagnostic text and counts are fragile because they reflect compiler phrasing; toolchain upgrades can require fixture churn even when Cargo behavior is unchanged.
- The caching tests cover a non-obvious bug class where Cargo might reuse prior success/failure state incorrectly when warning policy changes.
- `--keep-going` semantics are easy to regress because they involve partial success, artifact persistence, and delayed failure reporting.

## Test/Build Signals
- Signals include exact warning/error ordering, explicit exit status `101` on denied warnings, and artifact presence or absence after builds.
- The Clippy scenario proves `build.warnings` is enforced on wrapper-produced warnings, not just plain rustc.
- Passing cache tests shows warning-policy changes trigger the right reporting path even when compilation can be reused.
