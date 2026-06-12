# Research: sources/cargo/crates/rustfix/src/error.rs

## Purpose
Defines the small error surface used by the `rustfix` library and replacement engine. It captures invalid ranges, overlapping replacements, and UTF-8 conversion failures.

## Important APIs/Data Structures
The `Error` enum has `InvalidRange`, `DataLengthExceeded`, `AlreadyReplaced { range, is_identical }`, and `Utf8`. `AlreadyReplaced` is the most semantically important because it distinguishes exact duplicate edits from conflicting ones.

## Control Flow
There is no complex logic in this file; it provides typed results used by `replace::Data`, `CodeFix`, and `apply_suggestions`. `FromUtf8Error` is converted automatically through the transparent `Utf8` variant.

## Dependencies
Depends on `std::ops::Range` and `thiserror` derive support. The module is internal but its `Error` type is re-exported publicly by `lib.rs`.

## Integration Points
`replace_range` returns these errors during staging, `CodeFix::apply` uses them to decide whether to roll back, and `apply_suggestions` specifically special-cases `AlreadyReplaced { is_identical: true }` as a deduplication path.

## Risks
The enum is `non_exhaustive`, which protects future expansion but requires downstream pattern matches to include a fallback arm. Semantically, callers must understand that `AlreadyReplaced` is not always fatal if the conflicting replacement is byte-for-byte identical.

## Test/Build Signals
Behavioral coverage comes from `replace.rs` tests and the snapshot tests in `parse_and_replace.rs`. Those tests assert exact variants for invalid ranges, out-of-bounds edits, and duplicate insertions.
