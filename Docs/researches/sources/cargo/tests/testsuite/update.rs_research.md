# Research: sources/cargo/tests/testsuite/update.rs

## Purpose
This file is the primary regression suite for `cargo update`. It specifies how Cargo should update lockfiles and, for unstable breaking updates, rewrite manifest dependency requirements. Coverage spans conservative updates, recursive/aggressive updates, `--precise`, dry-run behavior, workspace/member-only updates, git revisions, yanked versions, behind-latest reporting, missing-feature handling, and the unstable `--breaking` workflow.

## Important APIs/Data Structures
- Registry helpers:
  - `Package` and `Dependency` model published crates, versions, features, yanking, alternative registries, and transitive requirements.
  - `registry::alt_init()` configures an alternative registry for multi-registry scenarios.
- Fixture helpers:
  - `project()`, `.file(...)`, `.build()`, `.change_file(...)`, `.read_lockfile()`, `.read_file(...)`, `.uncomment_root_manifest()`.
  - `git::new`, `git::new_repo`, `git::add`, `git::commit`, `git::tag` for git-source update tests.
- Assertion helpers:
  - `assert_e2e()` checks manifest/lockfile text preservation after updates.
  - `str!` normalizes stderr and JSON-like outputs.
- Core artifacts under test:
  - `Cargo.lock` contents and preservation of generated comments.
  - `Cargo.toml` dependency requirement rewrites during `--breaking`.
  - package ID specs like `serde:0.2.1`, `dep@1.0`, and full source-qualified package IDs.

## Control Flow
The file is organized as many scenario-driven tests. Major control-flow families:
1. Conservative normal updates:
   - update a direct dependency only when compatible,
   - avoid updating transitive dependencies unless needed,
   - support dry-run and behind-latest reporting.
2. Precise and recursive modes:
   - `--precise` downgrades/upgrades specific locked entries,
   - `--recursive`/`--aggressive` update transitive closure,
   - conflicting flag combinations fail early.
3. Lockfile and workspace handling:
   - first-run updates without an existing lockfile,
   - preserving top comments,
   - `--workspace` and member-targeted updates,
   - ordering behavior when workspace package versions change.
4. Source-specific cases:
   - git revision/tag/short-id updates,
   - multiple registries,
   - build metadata,
   - yanked releases.
5. Breaking updates behind `-Z unstable-options --breaking`:
   - stable-channel rejection unless unstable options are enabled,
   - manifest rewriting from `^1.0` to `^2.0`,
   - preservation of formatting/comments where only selected version strings change,
   - selective direct-dependency upgrades,
   - validation errors for pinned, renamed, non-upgradable, transitive-only, or malformed package specs,
   - platform-specific, dev, build, workspace, alternative-registry, and multi-source dependency cases.

The common execution pattern is:
1. seed registry/git state,
2. generate or update lockfile via `check`, `generate-lockfile`, or `fetch`,
3. publish or commit new versions,
4. run `cargo update ...`,
5. assert stderr plus resulting manifest/lockfile text.

## Dependencies
- `crate::prelude::*`
- `cargo_test_support::compare::assert_e2e`
- `cargo_test_support::registry::{self, Dependency, Package}`
- `cargo_test_support::{basic_lib_manifest, basic_manifest, git, project, str}`
- `git2::Repository` inside git-based scenarios

## Integration Points
- Directly exercises Cargo's resolver, lockfile writer, manifest editor, and package ID parsing.
- Integrates with:
  - dummy registry and alternative registry setup,
  - git source handling and revision fetching,
  - workspace inheritance (`workspace.dependencies`, `version.workspace = true`),
  - unstable feature gating via `.masquerade_as_nightly_cargo(&["update-breaking"])`.
- Validates both user-facing CLI output and persistent file mutations in `Cargo.toml` and `Cargo.lock`.

## Risks
- This suite mixes lockfile semantics with manifest-rewrite semantics, so refactors to either subsystem can create widespread churn.
- Many tests depend on exact stderr phrasing, including detailed notes and help text.
- The `--breaking` tests are especially brittle because they assert partial text preservation and formatting stability, not just semantic results.
- Git and alternative-registry scenarios increase environmental complexity and can hide subtle ordering or source-resolution regressions.
- Because test coverage is scenario-based, novel resolver corner cases may still escape if they do not resemble an existing pattern.

## Test/Build Signals
- Strongest signals:
  - exact lockfile version transitions (`[UPDATING]`, `[DOWNGRADING]`, `[ADDING]`),
  - file-content equality assertions preserving comments/formatting,
  - package-spec error messages for malformed or inapplicable targets.
- High-value behavioral signals include:
  - dry-run leaving both manifests and lockfiles unchanged,
  - `--workspace` updating only member versions,
  - yanked-version warnings without blocking explicit `--precise`,
  - behind-latest reporting in verbose dry-run mode,
  - `--breaking` rewriting only eligible caret-style direct dependencies.
- Build/test flow is mostly `check`/`generate-lockfile` driven rather than compile-heavy, so the suite is primarily a resolver/update contract signal.
