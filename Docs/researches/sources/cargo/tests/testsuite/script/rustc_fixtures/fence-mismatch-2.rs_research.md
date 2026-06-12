# Research: sources/cargo/tests/testsuite/script/rustc_fixtures/fence-mismatch-2.rs

## Purpose
This fixture extends fence mismatch coverage by combining a wrong-width close with a malformed extra-character close.

## Important APIs/Data Structures
- Opening `----cargo`.
- Subsequent `---cargo` line.

## Control Flow
The parser should first reject the width mismatch, then also complain that the later candidate close contains extra characters. The file captures multi-error behavior for malformed fence sequences.

## Dependencies
- Executed via `script/rustc.rs`.

## Integration Points
- Strengthens regression coverage for error recovery after an initial delimiter mismatch.

## Risks
- Secondary diagnostic ordering may be unstable across parser refactors.

## Test/Build Signals
- Paired `.stderr` asserts both expected errors.
