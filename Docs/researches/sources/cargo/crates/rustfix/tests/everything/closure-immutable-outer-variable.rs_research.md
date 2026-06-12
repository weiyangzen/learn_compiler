# Research: sources/cargo/crates/rustfix/tests/everything/closure-immutable-outer-variable.rs

## Purpose
Source fixture that triggers an error by assigning to an immutable captured variable inside a closure. It tests rustfix's ability to apply an insertion-only mutability fix.

## Important APIs/Data Structures
Defines `foo(mut f: Box<dyn FnMut()>)`, a local `let y = true;`, and a `move` closure that writes `y = false`. The important structure is the capture site that rustc can repair by modifying the binding.

## Control Flow
Compiled by the test harness to obtain live JSON diagnostics, then passed through `apply_suggestions` and compared with the fixed snapshot.

## Dependencies
Connected to the corresponding recorded JSON and fixed output file.

## Integration Points
Exercises the path where the replacement is not on the primary error span but on an earlier binding declaration. It also checks closure-related diagnostics rather than purely syntactic examples.

## Risks
Closure capture diagnostics are sensitive to compiler borrow-checker wording and span placement. A change in rustc could alter the fix location or applicability classification.

## Test/Build Signals
The test passes only if rustc emits a usable suggestion, rustfix inserts `mut ` correctly, and the fixed source compiles.
