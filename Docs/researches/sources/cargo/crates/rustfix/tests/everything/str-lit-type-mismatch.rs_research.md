# Research: sources/cargo/crates/rustfix/tests/everything/str-lit-type-mismatch.rs

## Purpose
Source fixture that triggers three type mismatches involving `&str` and byte-string literal forms. It checks that rustfix can rewrite several independent spans in one file.

## Important APIs/Data Structures
Declares `x`, `y`, and `z` with intentionally mismatched literal forms: two need a leading `b`, and one needs that prefix removed.

## Control Flow
Compiled by the test harness to produce three error diagnostics, then passed through rustfix and compared against the fixed snapshot.

## Dependencies
Paired with the `.json` and `.fixed.rs` fixtures for the same scenario.

## Integration Points
Exercises repeated suggestion extraction and application within a single file, helping validate that reverse-order application preserves byte offsets across multiple edits.

## Risks
If suggestion ordering changes, naive forward application could shift later offsets; this case is one reason the harness uses reverse-order application. Compiler diagnostics for literal mismatches may also evolve.

## Test/Build Signals
End-to-end passing requires all three fixes to apply correctly and the resulting file to compile.
