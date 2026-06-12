# Research: sources/cargo/crates/mdman/tests/invalid.rs

## Purpose
Checks that invalid Handlebars options usage in `mdman` fails with the expected error messages.

## Important APIs/data structures
- Helper `run(name, expected_error)`.
- Macro-generated tests:
  - `nested`
  - `not_inside_options`

## Control flow
- Builds a path under `tests/invalid/`.
- Calls `mdman::convert` in `Format::Man` mode with no URL or man mappings.
- Panics if conversion unexpectedly succeeds.
- Otherwise compares the error string against the expected snapshot text.

## Dependencies
- Internal crate APIs: `convert`, `Format`, `ManMap`.
- External: `snapbox`.
- Std: `PathBuf`.

## Integration points
- Directly validates `hbs.rs` helper invariants around `{{#options}}` nesting and `{{#option}}` placement.

## Risks
- Error strings are part of the assertion surface, so refactoring wording can break tests even when semantics stay correct.

## Test/build signals
- Focused negative coverage for the templating layer.
