# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-too-many-dashes.rs

## Purpose
This fixture verifies that frontmatter fence length is bounded and extremely long dash runs are rejected.

## Important APIs/Data Structures
- Very long opening and closing dash lines.
- Minimal TOML body `[dependencies]`.

## Control Flow
Cargo/rustc frontmatter handling encounters the oversized fence before any real manifest work and should emit an error from the delimiter validation path.

## Dependencies
- Paired with a `.stderr` assertion under `script/rustc.rs`.

## Integration Points
- Guards against pathological inputs that could stress scanners or create denial-of-service style parsing behavior.

## Risks
- If fence-length limits drift or disappear, malformed large inputs may become accepted or degrade parser performance.

## Test/Build Signals
- Expected failure via the fixture harness.
