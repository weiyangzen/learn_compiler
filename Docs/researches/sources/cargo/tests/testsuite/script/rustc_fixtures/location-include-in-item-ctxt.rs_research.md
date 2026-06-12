# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/location-include-in-item-ctxt.rs

## Purpose
This fixture verifies that item-context `include!` can inject a file beginning with frontmatter-looking syntax without treating it as frontmatter.

## Important APIs/Data Structures
- `include!("auxiliary/lib.rs");`
- Call site `foo(1);`.

## Control Flow
The included file should contribute a regular Rust item named `foo`. The parent file then compiles and calls that function in `main`.

## Dependencies
- Depends on `auxiliary/lib.rs`.
- Run through `script/rustc.rs`.

## Integration Points
- Complements the expression-context include case by covering item expansion behavior.

## Risks
- Over-broad frontmatter recognition in included files would erase the item definition and break callers.

## Test/Build Signals
- `//@ check-pass`.
- Successful fixture result depends on `foo` remaining available after inclusion.
