# Research: sources/cargo/deny.toml

## Purpose
Configures `cargo deny` checks for the Cargo workspace, covering dependency graph construction, advisories, licenses, duplicate/banned crates, and source provenance.

## Important APIs/Data Structures
The important data structures are the TOML sections `[graph]`, `[output]`, `[advisories]`, `[licenses]`, `[licenses.private]`, `[bans]`, `[sources]`, and `[sources.allow-org]`. Notable configured values include allowed SPDX licenses, `yanked = "warn"`, `multiple-versions = "warn"`, and `allow-registry = ["https://github.com/rust-lang/crates.io-index"]`.

## Control Flow
There is no runtime flow inside the file; external `cargo deny` commands consume these sections to decide how to build the dependency graph, which findings should warn or fail, and which licenses or registries are acceptable.

## Dependencies
Consumed by the external `cargo deny` tool rather than by workspace Rust code.

## Integration Points
Acts as policy for dependency hygiene across the workspace, complementing crate-level manifests and CI checks. The explicit license allowlist and source allowlist are the main integration boundaries with the wider ecosystem.

## Risks
This file still contains many template comments and placeholders, so maintainers must distinguish active policy from commented examples. Policy drift is a risk if workspace dependencies or publishing patterns change without corresponding config updates.

## Test/Build Signals
The configuration is a build-governance signal rather than executable code. Successful `cargo deny check ...` runs under this config indicate dependency and license policy conformance.
