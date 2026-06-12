# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/location-after-shebang.rs

## Purpose
This fixture verifies that a shebang line may precede frontmatter at the start of a script.

## Important APIs/Data Structures
- Shebang `#!/usr/bin/env -S cargo -Zscript`.
- Standard frontmatter block with dependency content.

## Control Flow
Cargo/rustc should skip the shebang, recognize the following frontmatter at the effective start of file, and then parse the remaining Rust code normally.

## Dependencies
- Included in the `script/rustc.rs` generated tests.

## Integration Points
- Critical for real executable scripts, where shebang handling precedes embedded manifest extraction.

## Risks
- Shebang offset handling bugs can shift reported spans or prevent frontmatter detection entirely.

## Test/Build Signals
- `//@ check-pass`.
- Success verified through the paired stdout manifest snapshot.
