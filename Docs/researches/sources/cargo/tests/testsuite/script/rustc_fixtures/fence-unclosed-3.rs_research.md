# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-unclosed-3.rs

## Purpose
This fixture locks in an “unfortunate recovery” path where malformed closing candidates inside code generate several layered diagnostics.

## Important APIs/Data Structures
- Opening `----cargo`.
- Indented expression `---x`.
- Expected downstream delimiter error on `}`.

## Control Flow
The parser treats the file as malformed frontmatter, finds a misleading candidate close inside the function body, emits close-mismatch and whitespace errors, then eventually reports a Rust delimiter mismatch.

## Dependencies
- Driven by `script/rustc.rs` with `.stderr` output.

## Integration Points
- Documents an edge case Cargo inherits from rustc parsing and should not silently reinterpret.

## Risks
- Multi-stage recovery is unstable; even harmless parser cleanups could shift the exact cascade.

## Test/Build Signals
- Failure case intentionally asserting a noisy but known diagnostic sequence.
