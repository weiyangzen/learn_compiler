# Research: sources/cargo/crates/rustfix/tests/everything/closure-immutable-outer-variable.fixed.rs

## Purpose
Golden output for the closure-capture mutability example. It shows the expected insertion of `mut` into a local binding so the closure can assign to the captured variable.

## Important APIs/Data Structures
The significant change is `let mut y = true;` inside `main`. The rest of the file preserves the closure and trait-object setup that originally triggered the compiler help.

## Control Flow
Contains a call to `foo(Box::new(move || y = false) as Box<_>)`, but its runtime behavior is not the testing focus. The file is used as a snapshot and compile target after fixes are applied.

## Dependencies
Paired with the unfixed source and recorded JSON for the same scenario.

## Integration Points
Documents that rustfix should be able to insert text at a zero-length span before an identifier, not only replace existing ranges.

## Risks
This case depends on compiler help pointing at the binding site rather than the closure body. If rustc changes the suggestion location, the expected output remains semantically right but may stop matching the emitted fix.

## Test/Build Signals
Used by `parse_and_replace.rs` for output comparison and successful recompilation checks.
