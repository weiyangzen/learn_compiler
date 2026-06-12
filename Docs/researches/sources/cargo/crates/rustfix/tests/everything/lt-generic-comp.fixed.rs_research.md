# Research: sources/cargo/crates/rustfix/tests/everything/lt-generic-comp.fixed.rs

## Purpose
Expected fixed source for the `<` versus generic-argument parsing ambiguity. It shows that the cast expression should be parenthesized before the comparison.

## Important APIs/Data Structures
The important transformation is `if (x as u32) < 4 { ... }`. The rest of the program is only scaffolding.

## Control Flow
Simple `main` with one `if` condition; as a test artifact, the runtime path is irrelevant. The file exists to verify textual rewriting and successful recompilation.

## Dependencies
Paired with the source and JSON fixtures for the same case.

## Integration Points
Documents a whole-expression replacement rather than a token insertion. It helps verify that rustfix can replace a subexpression with a parenthesized version while preserving surrounding syntax.

## Risks
Parser diagnostics for these ambiguities could evolve as the language changes. The expected fix also depends on preserving semantics of cast precedence exactly.

## Test/Build Signals
Used by the roundtrip harness as both the golden transformed output and a compile-success target.
