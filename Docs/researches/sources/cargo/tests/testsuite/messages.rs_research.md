# Research: sources/cargo/tests/testsuite/messages.rs

## Purpose
This file tests Cargo's handling of duplicated rustc diagnostics, primarily during `cargo test` where the same crate may be compiled as both `lib` and `lib test`. It ensures warnings are deduplicated intelligently and that hard errors are not printed multiple times.

## Important APIs and Data Structures
The key helper is `raw_rustc_output(project, path, extra)`, which invokes `rustc` directly, captures stderr even on failure, and strips summary lines like `warnings emitted` or `aborting due to`. `redact_rustc_message` then applies the standard snapshot redactions from `assert_e2e()` and `FilterPaths`. Tests rely on `Project`, `process`, `ProcessError`, and the testsuite prelude.

## Control Flow
Each test first captures a baseline rustc diagnostic stream directly, then runs Cargo and compares Cargo's stderr to a synthesized expected output that includes the raw diagnostic plus Cargo's own warning summary lines. One case covers basic identical-warning deduplication, one covers partial overlap where `lib test` has one extra warning beyond the shared one, and one ensures a compile error is reported once with Cargo's standard final error summary.

## Dependencies
This file depends on direct `rustc` subprocess execution through `cargo_test_support::process`, path redaction utilities, and the testsuite project harness. It also relies on rustc diagnostics being reproducible enough to use as a reference signal.

## Integration Points
The suite checks the interaction between Cargo's message cache/dedup logic and raw compiler output. It is specifically validating that Cargo can preserve the real rustc text while still collapsing duplicate diagnostics across multiple compilation units for the same package.

## Risks
This code is fragile by design because it derives expectations from live rustc output. If rustc changes formatting of summary lines or error streams, the normalizer may need updates. Still, the file is valuable because it protects against Cargo printing doubled warnings or errors, which is a persistent usability issue.

## Test/Build Signals
Signals are exact stderr matches built from redacted raw rustc output plus Cargo's summary lines, along with repeat runs that prove deduplicated messages remain stable under caching/fresh rebuild conditions. The absence of duplicated diagnostics is the core success condition.
