# Research: sources/cargo/crates/rustfix/tests/everything/handle-insert-only.rs

## Purpose
Source fixture that omits a comma between `match` arms to produce a syntax error with a simple insertion fix. It is a focused regression case for zero-length replacements.

## Important APIs/Data Structures
Contains a `match &Some(3)` with `&None => 1` immediately followed by `&Some(x) => x,`. The missing punctuation between those arms is the only intentional defect.

## Control Flow
Compiled by the test harness to produce diagnostics; rustfix then applies the comma insertion and compares against the fixed snapshot.

## Dependencies
Paired with its `.json` and `.fixed.rs` siblings in the `everything` suite.

## Integration Points
This source case drives the lower-level `replace_range(start..start, ",")` behavior exposed through compiler suggestions.

## Risks
Syntactic diagnostics for missing punctuation are usually stable, but exact spans and applicability may still vary between compiler versions. A tiny fixture like this is also fragile to incidental whitespace edits.

## Test/Build Signals
Passing means the compiler emits a usable help, rustfix inserts the comma at the right byte offset, and the fixed file compiles.
