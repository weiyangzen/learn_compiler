# Research: sources/cargo/tests/testsuite/member_discovery.rs

## Purpose
This file is a focused regression test for workspace member discovery with glob patterns. It checks that non-directory files matched by a glob like `crates/*` are ignored rather than treated as malformed workspace members.

## Important APIs and Data Structures
The test uses `cargo::core::Workspace`, `cargo::util::context::GlobalContext`, `cargo_util_terminal::Shell`, and test support helpers `paths`, `project`, and `registry::init`. The fixture data structure is a workspace manifest with `members = ["crates/*"]` plus both a real member directory and a stray file (`crates/.DS_Store`).

## Control Flow
`bad_file_member_exclusion()` builds the workspace, initializes a local registry to avoid network access, constructs a `GlobalContext`, creates a `Workspace` from the root manifest, and asserts that only one member exists and that its name is `bar`.

## Dependencies
This file depends directly on Cargo internals rather than going through a Cargo CLI command. It uses the testsuite prelude, Cargo workspace/context types, and registry initialization to ensure deterministic offline behavior.

## Integration Points
The test hits the workspace-member discovery code path that expands glob members and filters filesystem entries. It is a narrow unit-style integration check for how the core workspace loader treats non-directory matches.

## Risks
The case is small but useful because glob expansion bugs can easily appear only on messy filesystems. If member discovery starts probing every glob hit as a manifest candidate, this regression will reappear quickly.

## Test/Build Signals
Success is purely in-process: `Workspace::new` succeeds, `ws.members().count()` equals one, and the lone member name is `bar`. There is no subprocess output snapshot.
