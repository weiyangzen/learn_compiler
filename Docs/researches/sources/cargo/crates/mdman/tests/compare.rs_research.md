# Research: sources/cargo/crates/mdman/tests/compare.rs

## Purpose
Defines the golden-output regression tests for `mdman` by converting fixed markdown fixtures into all supported output formats and comparing them against checked-in expected files.

## Important APIs/data structures
- Helper `run(name)`.
- Macro `test!` generates five test functions: `formatting`, `links`, `options`, `tables`, `vars`.
- Uses `ManMap` and a base `Url` to exercise link rewriting.

## Control flow
- `run` builds the input path from `tests/compare/<name>.md`.
- Initializes a base URL and one explicit manual-page mapping for `other-cmd(1)`.
- Iterates over `Format::Man`, `Format::Md`, and `Format::Text`:
  - extracts the section from the input,
  - converts the file,
  - computes the expected snapshot path from the format extension,
  - compares raw output using `snapbox::assert_data_eq!`.

## Dependencies
- Internal crate APIs: `Format`, `ManMap`, `extract_section`, `convert`.
- External: `url`, `snapbox`.
- Std: `PathBuf`.

## Integration points
- This file is the main regression harness for formatter behavior.
- It ties the source fixtures to expected files under `tests/compare/expected`.

## Risks
- Snapshot updates must stay synchronized across three output formats per source fixture.
- The explicit `ManMap` only covers one cross-link case; other mapping edge cases are not covered here.

## Test/build signals
- Strong test signal: any formatter drift becomes a snapshot mismatch.
