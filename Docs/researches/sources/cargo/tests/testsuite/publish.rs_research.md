# Research: sources/cargo/tests/testsuite/publish.rs

## Purpose
This file is Cargo's broad regression suite for the `cargo publish` command. It exercises the end-to-end publish pipeline across local packaging, manifest verification, registry selection, authentication, upload request formation, post-upload waiting, workspace package selection, and failure/reporting behavior. The file is intentionally integration-heavy: each test builds a synthetic package or workspace, runs Cargo as a subprocess, and asserts against observed stderr/stdout plus the resulting registry upload payload when relevant.

## Important APIs/Data Structures
- `#[cargo_test]`: Marks each function as an integration test under Cargo's custom test harness.
- `project()` / `Project`: Builder used to create temporary package layouts, manifests, and source files before executing Cargo commands against them.
- `repo(...)` and `cargo_test_support::git`: Constructs Git-backed test repositories so publish behavior can be validated with VCS metadata, dirty working trees, ignored files, and nested repositories.
- `RegistryBuilder`: Configures fake registries with combinations of HTTP API, sparse or git-style index, alternative registry naming, auth tokens, and custom response behavior.
- `Package::new(...).publish()`: Seeds the synthetic registry index and download area with preexisting crates, used for duplicate-version, dependency, yanked-version, and workspace ordering scenarios.
- `publish::validate_upload`, `validate_alt_upload`, `validate_upload_with_contents`: Assertions over the generated `.crate` tarball contents and JSON metadata submitted to the registry API.
- `Response`: Used by some later tests to force API/server error conditions such as malformed JSON, HTTP failures, or rate limiting.
- `str![[...]]`: Fixture macro for tolerant stderr/stdout matching, including placeholders such as `[ROOT]`, `[ELAPSED]`, and unordered fragments.
- `paths::home()` / `paths::root()`: Test-support path helpers used for credential files, temporary repositories, and registry roots.
- `Arc<Mutex<...>>`: Imported for synchronized state in the more advanced simulated-registry tests that coordinate publish wait behavior and multi-package flows.

## Control Flow
- Helper setup is front-loaded through `CLEAN_FOO_JSON`, `validate_upload_foo`, and `validate_upload_li`, which define canonical expected upload metadata for common packages.
- Most tests follow a stable pattern:
  1. Build a fake registry with `RegistryBuilder` or `registry::init()`.
  2. Build a temporary package/workspace with `project()` or `repo(...)`.
  3. Run `cargo publish` with scenario-specific flags such as `--dry-run`, `--no-verify`, `--registry`, `--index`, `--workspace`, `-p`, or unstable `-Z` options.
  4. Assert on stderr/stdout and sometimes exit status.
  5. For successful uploads, inspect the submitted archive/JSON payload.
- The file's scenarios cluster into several behavioral groups:
  - Basic success cases for crates.io, alternative registries, explicit index URLs, HTTP registries, asymmetric tokens, and publish auto-selection when only one registry is allowed.
  - Manifest gating and dependency validation, covering missing dependency versions for git/path deps, unpublishable crates (`publish = false` or empty publish list), feature selection, patches, dev-dependency stripping, and versionless package handling.
  - Authentication and credential lookup, including deprecated `--token`, root-level credential keys, invalid/missing tokens, index token requirements, and ambiguous credential filenames.
  - VCS cleanliness and packaging context, including dirty repositories, ignored files, nested repos, publishing from subdirectories, and `.cargo_vcs_info.json` inclusion.
  - Registry/API error handling, including duplicate versions, bad sources, malformed JSON responses, non-JSON 200 responses, HTTP error codes, curl/network failures, and other API failures.
  - Publish completion waiting, with tests for first publish, subsequent publish, timeout behavior, dependency visibility delays, skip-wait flows, and git-based publish waiting.
  - Workspace/package-selection logic, including `--workspace`, multiple `-p` flags, glob selection, unpublishable members, missing members, circular publish dependencies, parallel workspace ordering, and partial publication when dependencies are not yet available.
- Assertions are intentionally output-driven. The tests validate user-facing diagnostics as part of Cargo's contract, not only internal success/failure states.

## Dependencies
- Internal test infrastructure from `crate::prelude::*` supplies the `cargo_test` macro and command assertion helpers.
- `cargo_test_support` provides the temporary project model, registry simulator, git repo helpers, path helpers, manifest constructors, and upload validation routines.
- Standard library usage is light and targeted:
  - `std::fs` for direct credential-file manipulation.
  - `std::sync::{Arc, Mutex}` for coordinated shared state in simulated registry behaviors.
- The file depends on Cargo test harness facilities that can impersonate nightly Cargo (`masquerade_as_nightly_cargo`) so unstable publish flags like `asymmetric-token` and `publish-timeout` can be exercised.

## Integration Points
- Tests couple directly to Cargo's publish command pipeline: manifest parsing, verification, packaging, registry resolution, auth lookup, tarball generation, and upload/wait logic.
- Registry simulation is a key integration seam. The tests assume Cargo will query/update an index, POST to `/api/v1/crates/new`, and interpret registry-side availability or errors consistently.
- Workspace tests integrate publish ordering with dependency graph analysis. They verify that Cargo chooses packages or rejects workspace commands based on member metadata and dependency constraints.
- Validation helpers tie this file to archive-generation and manifest-rewrite behavior. Several tests confirm the published manifest differs from the local manifest in expected ways, such as stripping dev-only dependency specifications or rewriting path/git dependencies.
- Output assertions integrate with Cargo's CLI UX contract. Changes to warning text, help hints, or progress sequencing will break this suite even if the underlying logic still functions.

## Risks
- The file is large and multiplexes many publish concerns, so regressions can hide behind brittle text fixtures. Small wording changes may produce noisy failures unrelated to semantic breakage.
- Because many tests use fake registries and synthetic delay/error responses, behavior can diverge from real hosted registries if production protocols change while the harness lags behind.
- Shared helper expectations like `validate_upload_foo` make common-case assertions concise, but they also centralize assumptions about archive contents and metadata; a legitimate publish-format change could fan out into many failures.
- Workspace and wait-for-publish tests are particularly sensitive to sequencing assumptions. If publish ordering, timeout defaults, or index-visibility semantics change, failures may be difficult to localize.
- Tests that bypass verification with `--no-verify` intentionally scope themselves to publish/upload behavior; they will not detect compile-time packaging regressions unless another scenario covers them.

## Test/Build Signals
- Successful publish flows generally assert the full lifecycle: `[UPDATING]`, `[PACKAGING]`, `[PACKAGED]`, optional `[VERIFYING]`/`[COMPILING]`, `[UPLOADING]`, `[UPLOADED]`, wait notes, and final `[PUBLISHED]`.
- Failure cases usually expect exit status `101` plus specific diagnostic messages, making this file a strong signal for CLI contract regressions.
- Archive validation checks confirm expected file lists such as `Cargo.lock`, `Cargo.toml.orig`, source files, and `.cargo_vcs_info.json` in VCS-backed cases.
- Workspace and timeout scenarios are meaningful integration signals because they touch multi-package orchestration rather than just single-package command plumbing.
- Presence of unstable-flag coverage (`-Zasymmetric-token`, `-Zpublish-timeout`) signals that this suite also guards nightly-only publish behavior, not only stable command paths.
