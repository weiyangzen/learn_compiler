# Research: sources/cargo/crates/rustfix/tests/everything/dedup-suggestions.json

## Purpose
Recorded warning fixture for the `forgetting_references` lint in a macro context. It exists to show how duplicate or overlapping suggestions arise from macro expansion.

## Important APIs/Data Structures
The diagnostic includes child help spans suggesting a multipart replacement from `std::mem::forget(&x);` to `let _ = &x;`, plus nested `expansion` metadata identifying the macro definition and invocation sites.

## Control Flow
The file is mainly consulted when the live compiler JSON diverges from expectations. Conceptually, it feeds `collect_suggestions`, which sees multiple replacements for the same logical change.

## Dependencies
Consumed by the `Diagnostic` schema and linked to the `dedup-suggestions.rs` fixture.

## Integration Points
Provides the concrete data shape behind the identical-replacement suppression path in `apply_suggestions`. Without this case, the deduplication branch would be much less justified.

## Risks
The JSON is long and compiler-specific, especially around macro `expansion` fields. Maintaining it manually would be error-prone, so it is best treated as a recorded snapshot.

## Test/Build Signals
Functions as a snapshot oracle for the macro-duplication regression. If actual compiler output changes, the harness will surface it via pretty-printed JSON comparison.
