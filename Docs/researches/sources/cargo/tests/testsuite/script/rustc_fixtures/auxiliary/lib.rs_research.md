# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/auxiliary/lib.rs

## Purpose
This auxiliary include file verifies that an item-context `include!` can consume content beginning with frontmatter-looking syntax and still provide a usable Rust item.

## Important APIs/Data Structures
- Leading `---something` / `---` sequence, which resembles frontmatter syntax but is embedded in an include target.
- Exported function `pub fn foo(x: i32) -> i32`.

## Control Flow
The file defines one public function returning `-x`. In the parent fixture, the file is included at item scope, then `main` calls `foo(1)` to demonstrate that the included item compiled and linked normally.

## Dependencies
- Consumed by `location-include-in-item-ctxt.rs`.
- Depends on Rust `include!` behavior at item scope.

## Integration Points
- Passed through the `script/rustc.rs` harness as a successful frontmatter-related regression case.
- Checks that frontmatter recognition stays restricted to allowed top-level file-start situations.

## Risks
- If rustc expands frontmatter parsing into included item sources indiscriminately, this file would stop defining `foo` and break the parent fixture.

## Test/Build Signals
- Expected to pass via the fixture harness.
- The successful build signal is the availability of `foo` after inclusion.
