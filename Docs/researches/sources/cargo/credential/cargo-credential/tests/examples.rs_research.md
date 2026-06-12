# Research: sources/cargo/credential/cargo-credential/tests/examples.rs

## Purpose
Integration tests for the example credential providers bundled with `cargo-credential`. They verify both protocol behavior and the special stdio redirection semantics promised by the library.

## Important APIs/Data Structures
Uses `snapbox::cmd::compile_example` and `snapbox::cmd::Command`. The two tests are `stdout_redirected` and `file_provider`, each feeding protocol JSON lines to a compiled example binary and asserting exact stdout/stderr.

## Control Flow
`stdout_redirected` compiles the `stdout-redirected` example, sends a single `get` request, and asserts that protocol hello/error JSON remain on stdout while the provider's informational stderr message stays on stderr. `file_provider` compiles the file-backed example, sends a login request followed by a get request in one session, asserts the exact protocol responses, and creates/removes a temporary directory for the JSON credential file.

## Dependencies
Uses `snapbox` and standard filesystem/path APIs. It depends on the example binaries and the `cargo-credential` protocol definitions those examples use.

## Integration Points
This file ties together the example providers, the library's top-level protocol loop, and the console-redirection mechanism. It is the practical proof that the library API can be used correctly by third-party providers.

## Risks
These tests assert exact JSON strings, so even benign protocol formatting changes will fail them. They also depend on example compilation working in the current workspace and target temp directory setup.

## Test/Build Signals
The tests are explicit, high-value integration signals: one for interactive/stdout behavior and one for stateful login/get credential flow.
