# Research: sources/gcc/gcc/testsuite/rust/compile/bad_tuple_index.rs

## Purpose
This file is a GCC Rust compile-suite regression for rejection of invalid syntax or typing. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Structs: `E`, `O`, `T`, `M`. Functions: `main`. Feature gates: `no_core`.

## Control flow
`main` calls `E`, `O`, `T`, `M`.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `let _fb = o.0b0; // { dg-error "tuple index should be a pure decimal literal" }`, `let _fo = o.0o0; // { dg-error "tuple index should be a pure decimal literal" }`, `let _fh = o.0x0; // { dg-error "tuple index should be a pure decimal literal" }`, `let _fua = o.0_; // { dg-error "tuple index should be a pure decimal literal" }`, and 23 more. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: tuple index should be a pure decimal literal.
