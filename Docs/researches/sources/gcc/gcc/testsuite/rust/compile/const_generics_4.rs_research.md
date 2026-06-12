# Research: sources/gcc/gcc/testsuite/rust/compile/const_generics_4.rs

## Purpose
This file is a GCC Rust compile-suite regression for const-generic parsing, defaults, and validation. It is primarily a diagnostic expectation, using a minimal crate to pin down front-end behavior around the constructs declared here.

## Important APIs/data structures
Structs: `Foo`, `Bar`, `Baz`. Feature gates: `no_core`.

## Control flow
There is no runtime `main`; the file is checked through top-level declarations and expected diagnostics.

## Dependencies
The file depends on the Rust front end's compile-suite harness plus any inline `dg-additional-options` directives: `// { dg-additional-options "-w" }`, `struct Foo<const N: usize = { M }>; // { dg-error "cannot find value .M. in this scope" }`, `struct Baz<const N: NotAType = { P }>; // { dg-error "could not resolve type path .NotAType." }`. It also depends on the usual minimal test scaffolding of `#![no_core]` and local lang items: none.

## Integration points
The file integrates directly with `testsuite/rust/compile` and is consumed by the Rust front end plus DejaGNU's diagnostic matcher. Its declarations are intentionally tiny so a failure points at one front-end subsystem rather than at downstream library code.

## Risks
The main risks are silent parser or type-check drift, feature-gate changes, and diagnostic churn. Because many of these files stub out `core` and lang items locally, regressions can also hide in how the front end resolves built-in traits, derives, or intrinsics without the real standard library present.

## Test/build signals
Explicit expectations: error: cannot find value .M. in this scope, error: could not resolve type path .NotAType.. Custom compiler flags in the header comment are part of the test contract and can be as important as the Rust source itself.
