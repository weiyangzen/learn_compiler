# Research: sources/cargo/crates/rustfix/tests/everything/replace-only-one-char.fixed.rs

## Purpose
Expected fixed source for an unused-variable warning where the compiler suggests prefixing the name with an underscore. It validates a tiny in-place replacement that expands one character into two.

## Important APIs/Data Structures
The meaningful text change is `let _x = 42;`. This tests replacement of a minimal span with a longer identifier.

## Control Flow
No important runtime flow; the file is a snapshot and compile oracle.

## Dependencies
Paired with the corresponding source and diagnostic fixtures.

## Integration Points
Demonstrates that byte-range replacements are not limited to whole tokens or statements; a one-character span can be replaced with a longer string cleanly.

## Risks
Short-range edits are easy to get wrong if byte offsets or UTF-8 assumptions drift, though this case is ASCII-only. Compiler wording changes around unused-variable fixes could also affect applicability.

## Test/Build Signals
Used by `parse_and_replace.rs` for both textual comparison and compile verification.
