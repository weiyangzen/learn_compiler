# Research: sources/cargo/crates/rustfix/tests/parse_and_replace.rs

## Purpose
Implements the main integration test harness for `rustfix`. It compiles fixture source files with `rustc`, extracts JSON diagnostics, applies suggestions, compares against checked-in snapshots, and verifies the fixed output compiles.

## Important APIs/Data Structures
Key helpers are `version`, `compile`, `compile_and_get_json_errors`, `compiles_without_errors`, and `test_rustfix_with_file`. It uses `rustfix::get_suggestions_from_json`, `rustfix::apply_suggestions`, `snapbox::Assert`, `serde_json::Value`, and the `fixmode::EVERYTHING` constant.

## Control Flow
Each generated test picks a fixture file, determines whether to skip it based on nightly requirements, compiles the original source to JSON diagnostics, selects a filter, parses suggestions, applies them in reverse order, normalizes output for snapshot comparison, and recompiles the expected fixed file. If the fixed source does not match, it also pretty-prints and compares the compiler JSON snapshot.

## Dependencies
Uses `anyhow`, `serde_json`, `snapbox`, `tempfile`, `Command`, and the public `rustfix` API. It also depends on an available `rustc` executable and optional nightly features depending on the fixture.

## Integration Points
This file ties together the whole crate: live compiler output, suggestion extraction, replacement application, snapshot maintenance, and final compilation validation. It is the best end-to-end description of how `rustfix` is expected to behave in practice.

## Risks
The harness is sensitive to rustc version changes, nightly availability, JSON formatting drift, and platform newline differences. Because it runs real compiler invocations, failures may come from toolchain environment issues as well as library regressions.

## Test/Build Signals
This file is itself the primary test/build signal for `rustfix`. It covers all `tests/everything/*.rs` fixtures, supports snapshot overwriting through `SNAPSHOTS=overwrite`, and recompiles expected fixed outputs to prove the suggested edits are semantically valid.
