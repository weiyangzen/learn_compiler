# Research: sources/cargo/crates/rustfix/tests/everything/use-insert.rs

## Purpose
Source fixture that defines `a::f` but calls `f()` without importing it. It triggers a compiler suggestion to insert a `use` statement.

## Important APIs/Data Structures
Defines module `a` with `pub fn f() {}` and a `main` that calls bare `f()`. The cross-scope function visibility is the key structure.

## Control Flow
Compiled by the test harness to generate the unresolved-name diagnostic, then fixed by inserting the import and compared against the expected result.

## Dependencies
Paired with `use-insert.json` and `use-insert.fixed.rs`.

## Integration Points
Exercises import insertion and start-of-file offsets through the normal compiler-diagnostic pipeline.

## Risks
Name-resolution suggestions can change if rustc alters import style or path display. The file also depends on the module being public enough for the suggested `use` to be valid.

## Test/Build Signals
Passing means rustc emits the import suggestion, rustfix inserts it at the file start, and the fixed file compiles.
