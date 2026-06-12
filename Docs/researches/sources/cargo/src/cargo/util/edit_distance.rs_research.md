# Research: sources/cargo/src/cargo/util/edit_distance.rs

## Purpose
This file provides a bounded Damerau-Levenshtein-style edit distance utility and helper functions for generating "did you mean" suggestions in Cargo diagnostics.

## Important APIs/data structures
- `edit_distance(a, b, limit) -> Option<usize>`: returns the distance if it does not exceed `limit`.
- `closest`: finds the closest candidate from an iterator using a key extractor.
- `closest_msg`: formats a standard help message using `closest`.

## Control flow
The algorithm lowercases both inputs, swaps them so the second is shorter, exits early when length difference already exceeds the limit, strips common prefix/suffix, and then runs dynamic programming with three rolling rows to support insertion, deletion, substitution, and adjacent transposition. `closest` caps search to distance `<= 3` and returns the minimum-distance candidate.

## Dependencies
Only standard `cmp` and `mem` are required.

## Integration points
This utility is reused anywhere Cargo wants typo suggestions. In the listed sources, `context/mod.rs` uses `closest_msg` to suggest valid template variables for `build.build-dir`.

## Risks
- Suggestions are intentionally conservative; valid but distant matches are omitted.
- The algorithm allocates per call based on the shorter string length, which is fine for diagnostics but not optimized for bulk fuzzy matching.

## Test/build signals
The file includes a unit test that exercises Unicode behavior and verifies distance symmetry across accented and multiline strings, which is a good signal for diagnostic correctness.
