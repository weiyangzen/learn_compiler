# Research: sources/cargo/tests/testsuite/lints/redundant_readme.rs

## Purpose
This file tests the `cargo::redundant_readme` lint, which warns only when `package.readme` redundantly spells out the default `README.md` location.

## Important APIs/Data Structures
- `project()` constructs manifests with different `readme` forms and corresponding files on disk.
- Relevant forms are explicit default `readme = "README.md"`, omitted readme, custom filename `FOO.md`, custom location `src/README.md`, and workspace-inherited readme.

## Control Flow
- `explicit_readme` is the sole warning case; Cargo should infer `README.md` automatically and suggest removal.
- `implicit_readme`, `custom_name`, and `custom_location` prove non-default but valid readme setups do not warn.
- `inherited` proves workspace inheritance does not trigger the lint even when the inherited value is `README.md`.

## Dependencies
- `crate::prelude::*`, `cargo_test_support::project`, `cargo_test_support::str`.

## Integration Points
- Integrates filesystem readme discovery with manifest metadata and workspace inheritance.
- Distinguishes between explicit redundancy and inherited/default behavior, so it is sensitive to how Cargo computes effective package metadata.

## Risks
- The inherited case shows the lint is intentionally conservative. A future attempt to lint "effective redundancy" more aggressively could break expected behavior here.
- This file depends on Cargo's default readme inference rules remaining exactly `README.md`-based.

## Test/Build Signals
- One exact warning snapshot and four silent-success cases provide the main evidence.
- Empty stderr in the non-warning cases is significant because the file is specifically about avoiding false positives.
