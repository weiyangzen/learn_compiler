# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-1.rs

## Purpose
This fixture checks recovery from an unclosed frontmatter block when a later feature attribute provides a good synchronization point.

## Important APIs/Data Structures
- Opening `----cargo` with no matching close.
- Later `#![feature(frontmatter)]` and valid `main`.

## Control Flow
The parser reports unclosed frontmatter, then uses the feature attribute to recover so the rest of the file parses as Rust. The comments note that this should suppress unrelated “missing main” fallout.

## Dependencies
- Executed through `script/rustc.rs`.

## Integration Points
- Important for diagnostic quality when Cargo users write malformed embedded manifests.

## Risks
- Recovery can easily regress and either swallow the rest of the file or emit cascaded nonsense diagnostics.

## Test/Build Signals
- Failure fixture focused on controlled recovery rather than only first-error detection.
