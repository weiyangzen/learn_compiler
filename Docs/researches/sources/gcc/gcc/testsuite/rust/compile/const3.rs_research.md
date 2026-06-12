# Research: sources/gcc/gcc/testsuite/rust/compile/const3.rs

## Purpose
This file is a GCC Rust compile-suite regression for const item and const evaluation handling. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Functions: `size`, `main`. Feature gates: `no_core`.

## Control flow
`main` calls `size`.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `let a = [15; size()]; // { dg-error "calls in constants are limited to constant functions, tuple structs and tuple variants" }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: calls in constants are limited to constant functions, tuple structs and tuple variants.
