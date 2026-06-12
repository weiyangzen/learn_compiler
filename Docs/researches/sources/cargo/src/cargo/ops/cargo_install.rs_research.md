# Research: sources/cargo/src/cargo/ops/cargo_install.rs

## Purpose
This module implements `cargo install` and `cargo install --list`. It resolves an installable package from registry/git/path/current-directory inputs, compiles the chosen binaries, stages them into the destination `bin` directory, updates install tracking metadata, and handles replacement/orphan cleanup.

## Important APIs/Data Structures
- `InstallablePackage<'gctx>` is the main working object. It owns the selected package, derived workspace, compile options specialized to that package, install root, rustc/target metadata, and install behavior flags.
- `Transaction` is an RAII rollback helper for newly installed binaries; if the install fails after files are moved into place, `Drop` removes them unless `success()` was called.
- `RustupToolchainSource` categorizes where rustup selected the active toolchain from so install can warn about implicit overrides.
- Public entry points are `install(...)` and `install_list(...)`.
- Supporting helpers include `is_installed`, `installed_exact_package`, `make_ws_rustc_target`, `remove_orphaned_bins`, `make_warning_about_missing_features`, and `get_rustup_toolchain_source`.

## Control Flow
`install` begins by resolving the install root and destination `bin` directory, loading source configuration, and optionally determining the current rustc version for MSRV-aware package selection. It then splits between single-crate and multi-crate installs.

For each requested crate, `InstallablePackage::new` validates argument combinations, selects the package from the chosen source, and constructs a workspace/rustc/target tuple through `make_ws_rustc_target`. Package selection differs by source: git sources read packages and may require disambiguation; path sources require a real crate root; registry-like sources may skip expensive updates when `installed_exact_package` proves an exact requested version is already installed. The method also rewrites compile options so the build only targets the selected package, and enforces binary availability for bare `cargo install`.

Before installation, the module checks duplicate handling. `--no-track` only does destination-file conflict checks; tracked installs query `InstallTracker` and may return `Ignored` unless `--force` is present. `install_one` then performs the actual install: it warns about implicit rustup toolchain overrides, selects or creates a target directory, checks yanked packages when a lockfile is in use, and invokes `ops::compile_ws`.

After compilation, it extracts produced binaries from `Compilation.binaries`, errors or warns when selected features yielded no installable binaries, and computes duplicate-vs-new binaries using install-tracker metadata. It copies or renames built artifacts into a staging directory inside the destination, then moves new binaries into place before replacements. If tracking is enabled, it records the new install, removes orphaned binaries from previous versions of the same package name, and saves tracker metadata. Only after all of that does it treat the transaction as successful and optionally clean up a temporary target directory.

Multi-crate install loops reuse the same logic but aggregate per-crate success/failure and emit a final summary. At the end, successful installs trigger a PATH warning if the destination `bin` directory is absent from `PATH`, and any queued multi-crate failures become a final error.

`install_list` is simpler: it loads the install tracker and prints installed package-to-binary mappings.

## Dependencies
- Deeply integrated with compile infrastructure via `CompileOptions`, `CompileFilter`, `Packages`, `compile_ws`, `DefaultExecutor`, and compilation outputs.
- Uses source abstractions (`GitSource`, `PathSource`, `SourceConfigMap`, registry `Source`) to normalize install inputs.
- Uses workspace/package metadata, edition/toolchain data, and install tracking from `common_for_install_and_uninstall`.
- Uses filesystem helpers, temporary directories, and shell/report APIs heavily.

## Integration Points
- Reuses the normal Cargo compile pipeline rather than having a separate installer build path.
- Interacts with install-tracker metadata to make upgrades/replacements idempotent and to support `cargo install --list`.
- Integrates with rustup environment conventions to warn when the active toolchain came from an implicit override.
- Uses ephemeral workspaces for registry installs, and real workspaces for git/path installs.

## Risks
- The install flow mixes source resolution, build orchestration, filesystem staging, and metadata updates. Failures between those phases can leave partial state unless every rollback path stays correct.
- `--no-track` disables locking/tracking protections, so concurrent installs can overwrite each other.
- Registry exact-version fast paths depend on `installed_exact_package`; if that heuristic becomes stale, Cargo may skip an update check it should have performed.
- Binary selection depends on compile target filtering and resolved features. The fallback warning path for "no binaries available using selected features" is defensive, but still indicates a fragile boundary with compile-unit selection.
- Temporary target directory cleanup is skipped or preserved in some failure modes by design, which is useful for debugging but can leave artifacts behind.

## Test/Build Signals
- The module exposes many stable command-level signals: `Ignored`, `Installing`, `Replacing`, `Installed`, `Replaced`, `Removing`, and `Summary`, plus explicit warnings for missing lockfiles, PATH issues, rustup overrides, and missing feature-gated binaries.
- Dry-run support goes through the real compile/install pipeline and ends with `aborting install due to dry run`, giving good non-destructive coverage.
- Error paths are rich and user-oriented: non-crate paths, current-directory misuse, missing binaries, duplicate destination files, and partial multi-crate failures all produce explicit messages.
- There are no inline tests in this file; correctness relies on integration tests spanning registry/git/path installs, upgrades, replacement/orphan removal, lock handling, and feature-gated binaries.
