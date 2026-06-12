# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/location-after-tokens.rs

## Purpose
This fixture asserts that frontmatter is only valid at the beginning of a file, not after existing Rust items or attributes.

## Important APIs/Data Structures
- Leading `#![feature(frontmatter)]` before the fence.
- Expected rust parse error `expected item, found '-'`.

## Control Flow
Because the feature attribute appears first, the later `---` sequence is no longer eligible for frontmatter parsing and should instead be treated as invalid Rust tokens.

## Dependencies
- Driven by the Cargo-side fixture harness.

## Integration Points
- Defines the location rule Cargo relies on when deciding whether a file is a script with embedded manifest.

## Risks
- If frontmatter detection broadens beyond file start, Cargo could reinterpret ordinary Rust files unexpectedly.

## Test/Build Signals
- Rust comment says defer-to-rustc and the paired stdout fixture captures that behavior.
