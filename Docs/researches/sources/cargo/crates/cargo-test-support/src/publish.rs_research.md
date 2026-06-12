# Research: sources/cargo/crates/cargo-test-support/src/publish.rs

## Purpose
Provides helpers for validating `cargo publish`/`cargo package` outputs and for generating registry index lines consistent with crates.io compatibility rules.

## Important APIs/Data Structures
- `validate_upload`, `validate_upload_with_contents`, and `validate_alt_upload` verify captured publish requests.
- `validate_crate_contents` checks `.crate` tarball structure and optionally file contents.
- `create_index_line` builds a JSON line for the registry index with support for `features2`, schema versions, rust-version, publish time, and links.
- `write_to_index` appends index entries and commits them for non-local registries.
- `split_index_features` separates namespaced/weak dependency features into `features2`.

## Control Flow
- Validation helpers resolve the expected upload capture file under the primary or alternate API path and delegate to `_validate_upload`.
- `read_new_post` parses Cargo’s publish wire format: little-endian JSON length, JSON payload, crate length, then crate bytes, finally asserting EOF.
- `validate_crate_contents_` gunzips the crate, checks the archive filename, reads entries into an in-memory directory, compares file sets, and asserts requested file contents.
- `create_index_line` mirrors crates.io backward-compat behavior by splitting advanced features into `features2` and assigning schema version `2` when needed.
- `write_to_index` appends the line to the computed dependency path and, for git-backed registries, stages and commits the updated file.

## Dependencies
- `crate::compare::InMemoryDir`
- `crate::registry::{self, FeatureMap, alt_api_path}`
- `flate2`
- `tar`
- `snapbox`
- `serde_json`
- `cargo_util::registry::make_dep_path`
- `git2`

## Integration Points
- Consumes the upload artifacts written by [src/registry.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/registry.rs) when simulating registry APIs.
- Used by publish/package-related tests to assert exact request payloads and generated archives.
- Shares `FeatureMap` and index semantics with the registry fixture code.

## Risks
- The upload format parser assumes the exact binary framing Cargo currently writes.
- `create_index_line` intentionally preserves historical compatibility quirks, so “cleanup” refactors could break older-client expectations.
- Tarball validation reads entries as UTF-8 strings, which is fine for Cargo fixtures but would reject arbitrary binary files.

## Test/Build Signals
- This module is a direct oracle for publish/package tests; mismatches in JSON, file lists, or contents are high-quality regression signals.
- Index-writing behavior also indirectly validates registry fixture correctness.
