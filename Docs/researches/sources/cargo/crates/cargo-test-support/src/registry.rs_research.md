# Research: sources/cargo/crates/cargo-test-support/src/registry.rs

## Purpose
Implements Cargo’s local test registry system, including on-disk and HTTP-backed registry fixtures, credential configuration, fake publish/download/index endpoints, and a builder for publishing synthetic packages into those registries.

## Important APIs/Data Structures
- Path helpers: `registry_path`, `api_path`, `dl_path`, `alt_registry_path`, `alt_dl_path`, `alt_api_path`.
- `Token`: registry auth representation, either plaintext or asymmetric PASETO secret key.
- `RegistryBuilder`: configures registry style, auth, HTTP serving, delayed index updates, custom responders, and Cargo config wiring.
- `TestRegistry`: built fixture with URLs, token accessors, and optional server handle.
- `HttpServer`, `HttpServerHandle`, `Request`, `Response`, and internal `Mutation` implement the fake registry server.
- `Package`: builder for synthetic packages with files, dependencies, features, metadata, local/alternative-registry toggles, and custom index-line behavior.
- `Dependency`: builder for dependency metadata emitted both into package manifests and index entries.
- `FeatureMap` is the feature table representation shared with publish helpers.

## Control Flow
- `RegistryBuilder::build` computes primary or alternate registry paths/URLs, optionally starts `HttpServer`, writes Cargo config and credentials files under the test `CARGO_HOME`, initializes a git index repository with `config.json`, and prepares the API directory.
- `HttpServer::start` accepts raw TCP connections, parses a minimal HTTP request, extracts selected headers/body, routes by method/path, and writes a simple HTTP response.
- `check_authorized` validates plaintext bearer tokens or asymmetric PASETO payloads, including URL, time, subject, mutation type, crate name/version, and publish checksum constraints.
- `route` dispatches reads to `index`/`dl`, publish to `check_authorized_publish`, and other mutation paths to simple `ok` responses after auth checks.
- `check_authorized_publish` persists the raw request body for later verification, decodes the framed publish payload, computes the uploaded crate checksum, validates authorization, and either immediately or asynchronously writes the crate and index entry via `save_new_crate`.
- `Package::publish` first creates a `.crate` archive, computes its checksum, synthesizes or overrides the index line, selects the correct registry path, and appends the entry.
- `Package::make_archive` auto-generates a manifest when needed, inserts files/symlinks/directories, and writes a deterministic uncompressed tar.gz payload.

## Dependencies
- `crate::git::repo`
- `crate::paths`
- `crate::publish::{create_index_line, write_to_index}`
- `cargo_util::{Sha256, paths::append}`
- `crates_io::NewCrate`
- `flate2`, `tar`
- `pasetors`
- `serde_json`
- `time`
- `url`
- `std::{collections, fs, io, net, path, thread}`

## Integration Points
- The registry fixture is tightly coupled with [src/publish.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/publish.rs) for upload verification and index-line generation.
- It relies on sandbox paths from [src/paths.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/paths.rs) and git helpers from [src/git.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/git.rs).
- Generated Cargo config and credentials files make this fixture part of the process-environment contract established in [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs).
- HTTP mode simulates sparse index, download, and API behaviors without needing a real registry service.

## Risks
- The HTTP parser is intentionally minimal and assumes well-formed requests; it is suitable for tests but not hardened.
- Auth logic implements detailed PASETO validation rules; subtle mistakes here could produce false confidence in credential-related tests.
- The module is large and stateful, with filesystem, git, network, and threading behavior all intertwined.
- Delayed index updates spawn detached threads, which can complicate timing-sensitive tests.

## Test/Build Signals
- This module is itself infrastructure for many Cargo integration tests, so failures here usually cascade widely but also localize quickly.
- Support for both file-based and HTTP-backed registries gives strong signals across resolution, publish, auth, and download code paths.
