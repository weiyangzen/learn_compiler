# Research: sources/cargo/crates/xtask-spellcheck/src/main.rs

## Purpose
Runs the `typos` spellchecker using a version compatible with the repository's CI workflow, installing or reusing a suitable binary as needed. It standardizes local spellcheck behavior against the version pinned in GitHub Actions.

## Important APIs/Data Structures
Key functions are `main`, `cli`, `exec`, `extract_workflow_typos_version`, `extract_typos_version_from_content`, `ensure_version_or_cargo_install`, and `get_typos_version`. Important constants are `BIN_NAME = "typos"` and `PKG_NAME = "typos-cli"`.

## Control Flow
`main` builds the CLI and delegates to `exec`. `exec` translates local flags into `typos` CLI arguments, loads Cargo workspace metadata, reads `.github/workflows/main.yml` to discover the required `typos` version, computes a tool cache directory under the build/target tree, ensures a sufficiently new binary exists either on PATH or in that cache, and then runs it in the workspace root. `ensure_version_or_cargo_install` first probes the user PATH, then a workspace-local cache, and finally runs `cargo install --locked --force --quiet typos-cli@<version>` if needed.

## Dependencies
Uses `cargo_metadata` for workspace discovery, `semver::Version` for version comparison, `clap` for CLI parsing, and standard process/environment/path APIs.

## Integration Points
This tool ties together Cargo metadata, GitHub workflow configuration, PATH probing, and a cached auxiliary binary under the workspace target directory. It is effectively a reproducibility shim between developer machines and CI.

## Risks
It assumes the workflow file contains a `uses: crate-ci/typos@v...` line in the expected format. Installation relies on network access and `cargo install`, so offline or locked-down environments may fail unless an adequate binary is already available.

## Test/Build Signals
The tool emits explicit stderr messages when it has to build `typos` from source and when it starts running it. Successful completion is the operational signal; version extraction failure or `cargo install` failure causes an immediate error.
