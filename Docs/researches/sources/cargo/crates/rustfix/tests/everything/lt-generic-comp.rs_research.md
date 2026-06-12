# Research: sources/cargo/crates/rustfix/tests/everything/lt-generic-comp.rs

## Purpose
Source fixture that intentionally writes `if x as u32 < 4` to trigger the generic-arguments-versus-comparison parse ambiguity. It provides a compact case for parenthesization fixes.

## Important APIs/Data Structures
Contains one local `x` and one `if` expression. The important structure is the cast expression directly before `<`.

## Control Flow
Compiled by the test harness to obtain rustc JSON, then fixed using rustfix and compared with the corrected snapshot.

## Dependencies
Paired with its recorded JSON and expected fixed source.

## Integration Points
Exercises expression replacement rather than declaration or import fixes, broadening the kinds of compiler suggestions covered by the test suite.

## Risks
As with similar parser examples, the emitted suggestion may change with compiler parser improvements. Small expression fixtures are also easy to perturb unintentionally.

## Test/Build Signals
The signal is end-to-end convergence to `lt-generic-comp.fixed.rs` and successful compilation of that fixed file.
