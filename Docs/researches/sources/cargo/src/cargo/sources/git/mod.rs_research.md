# Research: sources/cargo/src/cargo/sources/git/mod.rs

## Purpose
`git/mod.rs` is the organizing module for Cargo's git-source subsystem. It exposes the main `GitSource` type and selected helper types/functions, declares the private implementation modules, and defines the `fetch::RemoteKind` abstraction used by gitoxide-backed shallow-fetch logic.

## Important APIs/data structures
- Public re-exports:
  - `GitSource`
  - `GitCheckout`, `GitDatabase`, `GitRemote`
  - `fetch`, `resolve_ref`
- Private submodules:
  - `known_hosts`
  - `oxide`
  - `source`
  - `utils`
- Public nested module `fetch` defines:
  - `RemoteKind::{GitDependency, Registry}`
  - `RemoteKind::to_shallow_setting(repo_is_shallow, gctx)` to map Cargo unstable git feature flags into `gix::remote::fetch::Shallow`
  - type alias `Error` for gitoxide fetch error collation

## Control flow
There is no runtime orchestration here beyond `RemoteKind::to_shallow_setting`. That method inspects `gctx.cli_unstable().git` feature flags and returns `Shallow::NoChange` unless shallow dependency/index fetching is enabled or the repository is already shallow, in which case it requests `DepthAtRemote(1)`. The module otherwise serves as a namespace boundary and export surface.

## Dependencies
- Cargo unstable feature flags through `GlobalContext` and `GitFeatures`.
- gitoxide fetch types via `gix`.
- Internal git subsystem modules.

## Integration points
- External Cargo code imports git functionality from this module rather than from leaf modules directly.
- `RemoteKind` is consumed by `git/utils.rs` fetch dispatch and allows different shallow-clone policy for dependency repos versus registries.
- The module documentation ties this area to Cargo's mitigation for CVE-2022-46176 via `known_hosts`.

## Risks
- The file itself is low-risk, but its export choices define the public internal API surface for the rest of Cargo.
- `RemoteKind::to_shallow_setting` is feature-gated behavior, so changes in unstable flags alter fetch semantics globally.

## Test/build signals
This file has no direct tests. Confidence comes from its minimal logic and the heavier testing present in downstream modules such as `git/source.rs`, `git/utils.rs`, and `git/known_hosts.rs`.
