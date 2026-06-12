# Research: sources/cargo/crates/rustfix/tests/everything/use-insert.fixed.rs

## Purpose
Expected fixed output for an unresolved-name error repaired by inserting a `use` statement at the top of the file. It validates file-start insertion behavior.

## Important APIs/Data Structures
The central change is the new leading `use a::f;` followed by a blank line before the module definition. The rest of the file remains structurally identical.

## Control Flow
Contains a simple module and `main` calling `f()`, but it is used as a snapshot and compile target after rustfix inserts the import.

## Dependencies
Paired with its source and JSON fixtures.

## Integration Points
Exercises insertion at byte offset zero, which is a distinct boundary case for the replacement engine.

## Risks
Top-of-file insertions can interact badly with shebangs, attributes, or existing imports in more complex real sources, though this fixture keeps the case minimal. Snapshot formatting, including the blank line, is part of the expected result.

## Test/Build Signals
The roundtrip harness uses this file as the textual expected output and recompiles it to ensure the inserted import resolves the error.
