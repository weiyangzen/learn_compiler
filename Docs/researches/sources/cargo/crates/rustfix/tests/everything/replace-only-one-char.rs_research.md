# Research: sources/cargo/crates/rustfix/tests/everything/replace-only-one-char.rs

## Purpose
Source fixture that declares an unused local variable to trigger the underscore-prefix suggestion. It is the smallest end-to-end replacement example in the suite.

## Important APIs/Data Structures
Contains `let x = 42;` inside `main`. The sole meaningful token is the variable name.

## Control Flow
Compiled to warning JSON, then transformed through rustfix into the fixed snapshot.

## Dependencies
Paired with its `.json` and `.fixed.rs` siblings.

## Integration Points
Covers the path where the compiler suggests a local lexical tweak rather than a structural rewrite.

## Risks
Minimal tests are good for isolation but weak at exposing contextual interactions. This fixture mainly protects the most basic replacement plumbing.

## Test/Build Signals
The roundtrip harness checks that rustfix rewrites `x` to `_x` and that the resulting file compiles.
