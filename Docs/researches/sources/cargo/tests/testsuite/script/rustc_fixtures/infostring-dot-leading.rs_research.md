# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/infostring-dot-leading.rs

## Purpose
This fixture rejects infostrings that begin with a dot.

## Important APIs/Data Structures
- Opening line `---.toml`.

## Control Flow
The invalid infostring is detected immediately when the opening fence is parsed, producing a syntax error.

## Dependencies
- Executed through `script/rustc.rs`.

## Integration Points
- Constrains the grammar Cargo expects for embedded manifest infostrings.

## Risks
- Small local risk; mostly a grammar-regression sentinel.

## Test/Build Signals
- Failure fixture with invalid-infostring stderr.
