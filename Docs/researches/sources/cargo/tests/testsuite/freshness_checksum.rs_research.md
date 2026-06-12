# Research: sources/cargo/tests/testsuite/freshness_checksum.rs

## Purpose
This file is a large integration-style test suite for Cargo's checksum-based freshness mode behind `-Zchecksum-freshness`. Its role is to prove that Cargo can decide whether a target is fresh by hashing relevant inputs instead of relying only on mtimes, and that the feature interoperates with existing fingerprinting behavior across path dependencies, registries, workspaces, build scripts, environment variables, target settings, vendored sources, and interrupted builds.

## Important APIs/Data Structures
- `#[cargo_test]` and `#[cargo_test(nightly, ...)]` annotate each scenario as a test harness entry, with most coverage gated on nightly because the checksum mode is unstable.
- `project()` and chained `.file(...).build()` calls construct disposable package/workspace layouts used as fixtures.
- `Package::new(...).publish()` creates registry fixtures for dependency resolution and vendored-source scenarios.
- `Project::cargo(...)` drives Cargo commands and is the central test API; it is combined with helpers like `.masquerade_as_nightly_cargo(...)`, `.env(...)`, `.env_remove(...)`, `.cwd(...)`, `.with_stderr_data(...)`, `.with_stdout_data(...)`, `.with_status(...)`, and `.run()`.
- `assert_deps_contains(...)` inspects dep-info/fingerprint output in `binary_depinfo_correctly_encoded`, showing that the suite validates not only terminal output but internal dependency recording.
- File-system time and layout manipulators such as `move_into_the_future`, `move_into_the_past`, `change_file`, `rename`, and direct `fs` calls are core to the suite because many scenarios are about distinguishing real content changes from timestamp or path movement noise.
- `TcpListener`, `thread::spawn`, `OpenOptions`, and `Stdio` appear in synchronization-heavy tests such as mid-build mutation and interrupted linking; those tests simulate race conditions around fingerprint persistence.
- The suite relies on Cargo's verbose diagnostics like `[DIRTY]`, `[FRESH]`, and dependency-rebuilt reasons as the observable data structure for freshness decisions.

## Control Flow
The file is organized as many independent tests that repeat a common pattern: create a synthetic project, run an initial build/check to establish fingerprints, mutate one variable, rerun Cargo, and assert whether the package is rebuilt or treated as fresh.

Early tests validate basic feature gating and core checksum semantics. `non_nightly_fails` ensures the flag is rejected on stable; `checksum_actually_uses_checksum`, `checksum_build_compatible_with_mtime_build`, and `same_size_different_content` verify that content hashing survives timestamp skew and catches same-size edits that mtime-only logic could miss.

The middle of the file broadens the matrix of fingerprint inputs. Representative cases cover binary dep-info encoding, path and workspace dependency propagation (`rebuild_sub_package_then_while_package`, `same_build_dir_cached_packages`), feature/profile/bin-target cache partitioning, optional or unused dependency behavior, patched dependencies, edition changes, panic mode and linker changes, and environment-driven rebuilds through both manifest-derived variables and `env!`/`option_env!` usage in code.

Later tests stress failure and recovery paths. `rebuild_on_mid_build_file_modification` mutates a source file while a proc-macro dependency is compiling; `script_fails_stay_dirty` ensures a failed build script does not leave stale fingerprints marked fresh; `linking_interrupted` kills Cargo during linking and checks that subsequent runs do not trust partially produced artifacts; the vendored-source tests verify Cargo skips checksum verification for selected `CARGO_HOME` subdirectories but enforces it for real vendored sources before recompilation.

The final section focuses on regressions around special storage locations and incremental rebuild state. Examples include cache handling inside `CARGO_HOME`, build-script rerun interactions with incremental `cargo check`, and selected path filters where checksum verification should or should not occur.

## Dependencies
- `crate::prelude::*` supplies the test harness surface, including the `cargo_test` macro and `IntoData`-style assertion machinery.
- `cargo_test_support` provides nearly all fixture-building APIs: `project`, `basic_manifest`, `basic_lib_manifest`, `rustc_host`, `rustc_host_env`, `str!`, and registry helpers.
- `cargo_test_support::registry::Package` is used for fake published crates.
- `super::death` is used to inject Ctrl-C during interrupted-link tests.
- Standard library dependencies are not incidental here: `std::fs`, `std::io`, `std::net::TcpListener`, `std::process::Stdio`, and `std::thread` are used to manufacture timing-sensitive and file-system-sensitive states that Cargo must handle.

## Integration Points
- The suite integrates directly with Cargo's unstable checksum fingerprinting path via `-Zchecksum-freshness`, and in some tests combines it with other unstable behavior such as `-Zbinary-dep-depinfo`.
- It exercises Cargo's dependency graph invalidation, target fingerprint directories, dep-info generation, build-script execution model, workspace target-dir sharing, and source verification logic.
- It crosses into rustc integration by checking whether changes in `RUSTFLAGS`, linker settings, manifest-derived `CARGO_PKG_*` environment variables, or code-level environment macros become part of Cargo's rebuild key.
- Registry and vendoring scenarios connect the suite to source replacement and checksum verification behavior, including the distinction between editable cache-like directories and immutable vendored directories.

## Risks
- Because the suite asserts exact or near-exact verbose diagnostics, it is tightly coupled to Cargo's user-facing wording for dirty/fresh reasons; benign message changes can break tests.
- Many tests depend on synthetic timestamp movement, sleeps, or socket/thread coordination. That makes them sensitive to platform timing behavior and to changes in how Cargo persists fingerprints.
- The file mixes broad feature coverage with localized regressions. A future maintainer can easily miss that seemingly small changes in fingerprint inputs may affect distant scenarios such as vendored-source verification or interrupted-link cleanup.
- Some tests implicitly document policy decisions rather than pure mechanics, for example which `CARGO_HOME` subdirectories skip verification. If the product policy changes, failures here may require deliberate re-baselining rather than bug fixes.

## Test/Build Signals
- Success is primarily observed through `cargo` stderr snapshots: `[COMPILING]`/`[CHECKING]` means invalidation happened, `[FRESH]` or a bare `[FINISHED]` after a second run means cache reuse worked.
- Verbose `[DIRTY] ... reason` lines are the main signal for which fingerprint input changed, covering file size/content, dependency rebuild propagation, environment changes, and config changes.
- Some tests add stronger structural checks: `assert_deps_contains` inspects dep-info contents, `glob(...).count()` verifies artifact multiplicity, and command exit statuses validate failure modes like checksum mismatches or missing source files.
- The file itself is a build-signal map for Cargo internals: if checksum freshness regresses, these tests will fail across content hashing, dependency propagation, source verification, or interruption recovery rather than only at the final compile step.
