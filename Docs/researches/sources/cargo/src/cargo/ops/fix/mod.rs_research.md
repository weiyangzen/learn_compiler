# Research: sources/cargo/src/cargo/ops/fix/mod.rs

## Purpose
This is Cargo’s main `cargo fix` implementation. It handles preflight safety checks, manifest migration helpers, edition-specific migration behavior, and the proxy-mode execution path where Cargo re-invokes itself as a `rustc` wrapper to collect and apply rustfix suggestions.

## Important APIs/Data Structures
- `FixOptions`: top-level configuration for edition migration, idioms, compilation, VCS safety, and broken-code mode.
- `EditionFixMode`: either relative-next migration or forced migration to a concrete edition.
- `fix(gctx, original_ws, opts)`: main user-facing entrypoint.
- `fix_get_proxy_lock_addr()`: detects proxy mode via `__CARGO_FIX_PLZ`.
- `fix_exec_rustc(gctx, lock_addr)`: rustc-wrapper execution path.
- Manifest helpers: `fix_manifests`, `migrate_manifests`, `rename_*`, `remove_ignored_default_features_2024`.
- Resolver diagnostics: `check_resolver_change`, `report_maybe_diesel`.
- Proxy execution state: `FixedCrate`, `FixedFile`, `FixArgs`, `rustfix_crate`, `rustfix_and_fix`.

## Control Flow
- `fix` starts with `check_version_control`, rejecting unsafe dirty/staged/no-VCS states unless explicitly allowed.
- It computes member package selection from compile specs, optionally performs manifest migration for edition mode, checks resolver behavior changes, and patches embedded manifests that lack explicit edition metadata.
- The workspace is reloaded after manifest mutation.
- Cargo then starts a `LockServer` and configures a `ProcessBuilder` that points back to the Cargo executable itself, with internal environment variables carrying lock server address, broken-code mode, edition mode, idiom mode, and sysroot path.
- A `RustfixDiagnosticServer` is installed so proxy subprocesses serialize diagnostics.
- `primary_unit_rustc` is replaced with the wrapper process, then `ops::compile` drives the build graph.
- In proxy mode, `fix_exec_rustc` reconstructs the real rustc invocation, runs rustfix loops, applies edits, reruns rustc for verification, and either preserves edits, reverts them, or exits with the initial compiler status depending on outcome.

## Dependencies
- Heavy coupling to `cargo_compile`, resolver APIs, manifest editing, VCS detection, lock coordination, and the `rustfix` crate.
- Uses `git2` for cleanliness checks.
- Uses `toml_edit` and schema types for edition-2024 manifest rewriting.
- Uses Cargo shell/reporting utilities for warnings and migration notices.

## Integration Points
- Re-exported through `ops::mod`, so command handlers consume this module indirectly.
- Alters `CompileOptions.build_config.primary_unit_rustc`, which is the key hook that turns compile into a fix-aware build.
- Edition migration behavior reaches into resolver logic by comparing v1 and v2 feature resolution.
- Writes source files and manifests directly, and can revert source edits when validation fails.

## Risks
- The proxy-wrapper design is stateful and environment-variable driven; incorrect propagation can make fix runs non-deterministic.
- `check_resolver_change` warns but does not prevent migrations that alter feature activation, so semantic changes can survive successful syntax fixes.
- Automated manifest rewrites for 2024 migration may collide with hand-formatted TOML or unusual workspace layouts.
- Broken-code mode intentionally permits unverifiable edits, which weakens the normal safety guarantees.

## Test/Build Signals
- The file has extensive `tracing` instrumentation and shell status output such as `Migrating`, `Fixed`, and resolver notes.
- Build success is validated by rerunning rustc after fixes are applied.
- Failure handling is explicit: revert on verification failure, print first-pass diagnostics for debugging, and preserve rustc exit semantics through `exit_with`.
