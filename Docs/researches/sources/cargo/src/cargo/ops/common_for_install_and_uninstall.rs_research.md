# Research: sources/cargo/src/cargo/ops/common_for_install_and_uninstall.rs

## Purpose
Provides shared infrastructure for `cargo install` and `cargo uninstall`: installation metadata tracking, install-root resolution, package selection from sources, duplicate-binary detection, freshness checks, and executable-name derivation.

## Important APIs/Data Structures
- `InstallTracker` owns synchronized access to `.crates.toml` (v1) and `.crates2.json` (v2).
- `CrateListingV1` and `CrateListingV2` persist installed package-to-binary mappings; v2 additionally stores feature/profile/target metadata in `InstallInfo`.
- Public helpers include `resolve_root`, `path_source`, `select_dep_pkg`, `select_pkg`, and `exe_names`.
- `InstallTracker::check_upgrade` is the key reinstall/up-to-date decision point.

## Control Flow
`InstallTracker::load` opens and locks both metadata files, parses them, and syncs v2 from v1 so older Cargo versions remain interoperable. `check_upgrade` computes the executable names implied by the current compile filter, detects duplicates in the install destination, and classifies the install as fresh, dirty-forced, or conflicting based on force mode, package/source/version equality, git precise revisions, and stored install settings.

The tracker also supports marking installs, removing bins, and atomically saving both metadata formats. Outside the tracker, `resolve_root` resolves install destinations from CLI flag, environment, config, or Cargo home while warning about deprecated relative config behavior. `select_dep_pkg` and `select_pkg` acquire the global package-cache lock, query candidate packages from sources, enforce MSRV compatibility where available, download selected packages into a `PackageSet`, and produce helpful ambiguity errors for multi-package git repositories. `exe_names` maps compile filters to concrete platform executable file names.

## Dependencies
- Core Cargo model: `Package`, `PackageId`, `Dependency`, `Target`, `FeatureValue`, `SourceId`, `PackageSet`.
- Source/query layer: `PathSource`, generic `Source`, `SourceMap`, `QueryKind`.
- Compile configuration: `CompileOptions`, `CompileFilter`, `FilterRule`, `Freshness`, `DirtyReason`.
- Config/filesystem utilities: `GlobalContext`, `Filesystem`, `FileLock`, config-relative path handling, cache locks.

## Integration Points
- Shared by install and uninstall command implementations.
- Persists on-disk metadata that Cargo uses to determine ownership of installed binaries and whether reinstalls are necessary.
- Connects registry/git/path sources to the package-selection logic used before compilation or removal.

## Risks
- Dual-format metadata compatibility is complex: v1 remains the source of truth during the transition, so bugs in sync logic can leak across Cargo versions.
- Freshness checks intentionally ignore some fields and treat path installs as always dirty; this is pragmatic but can differ from user expectations.
- Duplicate-binary handling is safety-critical because it prevents accidental overwrite of executables installed by other packages.
- Source querying and MSRV checks are network/cache sensitive and hold a global package-cache lock, so concurrency or performance issues here can affect install UX broadly.

## Test/Build Signals
Signals include successful parsing/sync of `.crates.toml` and `.crates2.json`, correct freshness classification in `check_upgrade`, precise duplicate-binary diagnostics, and MSRV-aware package selection errors. The config-root warning path around trailing slashes is also a notable compatibility signal for future behavior changes.
