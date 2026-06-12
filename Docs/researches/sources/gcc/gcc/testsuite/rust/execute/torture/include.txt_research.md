# Research: sources/gcc/gcc/testsuite/rust/execute/torture/include.txt

## Purpose
This file is a `text fixture` under `gcc/testsuite/rust/execute/torture` that locks down a plain-text include fixture consumed by include-style tests.

## Important APIs/data structures
- The payload is raw text rather than Rust syntax: `hello, include!`.

## Control flow
- There is no executable control flow in this fixture; consumer tests validate that the text is included verbatim at compile time or runtime.

## Dependencies
- The file has no standalone code dependency graph; its entire purpose is to be consumed as external text by include-oriented tests.

## Integration points
- This fixture integrates indirectly: other torture tests can include or read it, and those sibling executions validate its content.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the a plain-text include fixture consumed by include-style tests contract that this file isolates.
- The fixture is tiny, so its main risk is accidental editing that changes exact text and silently invalidates consumers expecting a stable payload.

## Test/build signals
- There is no standalone build or run step in this file; its signal is the exact text payload that consumer tests expect to include.
