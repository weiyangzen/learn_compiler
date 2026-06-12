# Research: sources/cargo/tests/testsuite/locate_project.rs

## Purpose
This file tests the `cargo locate-project` command, especially how it resolves package roots versus workspace roots in complicated workspace topologies. It covers output format selection, missing members, explicit `workspace = ".."` pointers, sibling workspaces, `members` versus `exclude`, invalid `default-members`, globbed members, path dependencies that implicitly join a workspace, and nested independent workspaces.

## Important APIs and Data Structures
The suite uses `project()` to synthesize directory layouts and `str!` to assert either JSON or plain-text output. The essential manifest structures are `[workspace]`, `members`, `exclude`, `default-members`, package-local `workspace = "..."`
links, and plain package manifests placed under different directories.

## Control Flow
The early tests validate the basic command contract: default JSON output, `--message-format plain`, and rejection of invalid formats. The bulk of the file then changes the current working directory into different members or non-members and runs `cargo locate-project --workspace`, asserting whether Cargo returns the workspace root, the current package root, or a workspace-membership error. The later cases prove special handling for glob members, workspaces located in sibling directories, nested package directories that are not actual members, and nested packages that define their own independent `[workspace]`.

## Dependencies
This file depends on the testsuite prelude plus `cargo_test_support::project` and `cargo_test_support::str`. It indirectly depends on Cargo's workspace membership discovery and on the CLI command that surfaces that discovery result.

## Integration Points
`cargo locate-project` is a thin command over workspace/package discovery, so these tests are effectively integration tests for the workspace resolver exposed through the CLI. They also verify that diagnostic suggestions for broken membership point users toward `members`, `exclude`, or an empty `[workspace]` table.

## Risks
Workspace resolution is full of edge cases, and this file codifies many of them. Any change in precedence between `members` and `exclude`, treatment of missing members, or path-dependency membership inference will break behavior here. The tests are also snapshot-sensitive because the command prints long prescriptive error messages.

## Test/Build Signals
Signals are precise stdout JSON objects containing the chosen `root`, plain-path stdout for `--message-format plain`, and status-101 errors for invalid workspace membership or bad `default-members`. There is no compile path; success is entirely about correct root discovery.
